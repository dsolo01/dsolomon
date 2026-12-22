/* Website renderer. Edit portfolio-data.js for content changes. */
(() => {
  'use strict';
  const data = window.PORTFOLIO;
  const id = name => document.getElementById(name);
  const element = (tag, value, cls) => {
    const node = document.createElement(tag);
    if (value !== undefined && value !== null) node.textContent = value;
    if (cls) node.className = cls;
    return node;
  };
  const add = (parent, tag, value, cls) => {
    const node = element(tag, value, cls);
    parent.appendChild(node);
    return node;
  };
  const url = (value) => {
    if (!value || typeof value !== 'string') return null;
    try {
      const parsed = new URL(value, document.baseURI);
      return ['https:', 'http:', 'mailto:', 'file:'].includes(parsed.protocol) ? value : null;
    } catch { return null; }
  };
  const link = (parent, text, href, cls) => {
    const safe = url(href);
    if (!safe) return;
    const a = add(parent, 'a', text, cls); a.href = safe;
    if (safe.startsWith('https:') || safe.startsWith('http:')) {
      a.target = '_blank'; a.rel = 'noopener noreferrer';
    }
  };
  try {
    if (!data) throw new Error('Missing portfolio data');
    document.title = data.siteTitle;
    document.querySelector('.brand span:last-child').textContent = data.name;
    id('hero-eyebrow').textContent = data.hero.eyebrow;
    id('hero-headline').append(document.createTextNode(data.hero.headline), element('span', data.hero.headlineAccent));
    id('hero-description').textContent = data.hero.description;
    data.hero.metrics.forEach(metric => {
      const holder = add(id('hero-metrics'),'div',null,'metric');
      add(holder,'strong',metric.value); add(holder,'span',metric.label);
    });
    data.projects.forEach(project => {
      const card = add(id('project-list'),'article',null,'project');
      card.dataset.category = project.category;
      if (url(project.image)) {
        const img=add(card,'img',null,'project-image');
        img.src=project.image; img.alt=project.imageAlt||project.title; img.loading='lazy';
      }
      const head = add(card,'div',null,'project-head');
      add(head,'small',project.label); add(head,'h3',project.title);
      const body = add(card,'div',null,'project-body');
      add(body,'div',project.organization,'org'); add(body,'p',project.summary);
      const tags=add(body,'div',null,'tags');
      project.tags.forEach(tag=>add(tags,'span',tag,'tag'));
      if (project.projectUrl) link(body,project.projectUrlLabel||'View project',project.projectUrl,'project-link');
      const details=add(body,'details'); add(details,'summary','Read case-study summary');
      const dl=add(details,'dl');
      project.details.forEach(detail=>{add(dl,'dt',detail.label);add(dl,'dd',detail.description)});
    });
    id('about-heading').textContent=data.about.heading;
    data.about.paragraphs.forEach(p=>add(id('about-paragraphs'),'p',p,'intro'));
    data.about.skills.forEach(skill=>{
      const group=add(id('skill-groups'),'div',null,'skill-group');
      add(group,'h3',skill.heading);add(group,'p',skill.description);
    });
    data.credentials.forEach(credential=>{
      const item=add(id('credential-grid'),'article',null,'credential');
      add(item,'div',credential.shortName,'credential-mark');
      const body=add(item,'div');
      add(body,'h3',credential.title);add(body,'p',credential.description);
      if(credential.verificationUrl)link(body,'Verify credential',credential.verificationUrl,'credential-link');
    });
    id('presentations').textContent=data.presentations;
    const resume=id('resume-sheet');
    add(resume,'h3',data.name+', '+data.certificationsShort);
    add(resume,'p',data.resume.headline,'headline');add(resume,'p',data.resume.summary);
    add(resume,'h4','Professional experience');
    data.resume.jobs.forEach(job=>{
      const item=add(resume,'div',null,'job');
      const title=add(item,'div',null,'jobtitle');
      add(title,'strong',job.title);add(title,'time',job.dates);
      const ul=add(item,'ul');job.bullets.forEach(b=>add(ul,'li',b));
    });
    add(resume,'h4','Education & certifications');
    data.resume.educationAndCertifications.forEach(x=>add(resume,'p',x));
    add(resume,'h4','Technical & delivery skills');add(resume,'p',data.resume.technicalSkills);
    add(resume,'h4','Professional presentations');add(resume,'p',data.resume.presentations);
    id('footer-name').textContent=data.name+', '+data.certificationsShort+' · Geospatial & project management';
    data.contactLinks.forEach(x=>link(id('contact-links'),x.label,x.url,'contact-item'));
    const filters=document.querySelectorAll('.filter');
    const projects=document.querySelectorAll('.project');
    const update=selected=>{
      let count=0;
      projects.forEach(card=>{
        const show=selected==='all'||card.dataset.category===selected||card.dataset.category==='both';
        card.hidden=!show;
        if(show)count++;
      });
      id('filter-status').textContent='Showing '+count+' experience '+(count===1?'summary.':'summaries.');
    };
    filters.forEach(button=>button.addEventListener('click',()=>{
      filters.forEach(b=>b.setAttribute('aria-pressed',String(b===button)));
      update(button.dataset.filter);
    }));
    update('all');
  } catch (error) {
    id('content-error').hidden=false;
    id('content-error').textContent='Portfolio content could not be loaded. Please check portfolio-data.js for errors.';
    console.error(error);
  }
})();
