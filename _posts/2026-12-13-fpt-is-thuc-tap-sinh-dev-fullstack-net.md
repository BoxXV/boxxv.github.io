---
layout: post
categories: ["Sự nghiệp & Phỏng vấn"]
title: "Thực tập sinh Dev Fullstack (.NET)"
subtitle: "FPT IS tuyển thực tập backend .NET / ASP.NET Core, SQL Server và RESTful API tại Keangnam Landmark 72, Hà Nội"
date: 2026-12-13 14:30:00 +0700
image: "img/2026/IT Careers in Vietnam.png"
career: true
tags:
- Tuyển dụng
- FPT IS
- Thực tập
- Fullstack
- .NET Core
- ASP.NET Core
- SQL Server
- RESTful API
- Hà Nội
series: "FPT IS tuyển thực tập sinh CNTT DevOps, Full-Stack và Tester tại Hà Nội"
series_order: 2
---

> **Thông tin nhanh**
> - **Vị trí:** Thực tập sinh Dev Fullstack (.NET)
> - **Công ty:** FPT IS (FPT Information System)
> - **Ngành nghề:** Công nghệ thông tin – Phần mềm
> - **Cấp bậc:** Thực tập
> - **Nơi làm việc:** Keangnam Landmark 72, E6 Phạm Hùng, Yên Hòa, Hà Nội
> - **Ứng tuyển ngay:** [Ms. Bích Ngọc](https://www.facebook.com/groups/2394088220661090/user/100049487569395/)
> - **Số điện thoại:** 0368 055 523
> - **Email:** Ngocnb69@fpt.com
> - **Ngày đăng:** 29/10/2026
> - **Hạn ứng tuyển:** 31/12/2026

## Mô tả công việc

- Phát triển và vận hành hệ thống backend sử dụng .NET / ASP.NET Core.
- Làm việc với cơ sở dữ liệu SQL Server.
- Phối hợp với frontend, QA và các team liên quan.

## Yêu cầu

- Tốt nghiệp cao đẳng hoặc đại học chuyên ngành Công nghệ thông tin, Khoa học máy tính… và các chuyên ngành liên quan.
- Hiểu biết về C#, ASP.NET, .NET Framework/Core và Entity Framework; có kinh nghiệm với các mẫu kiến trúc .NET Core và RESTful API.
- Có hiểu biết về ngôn ngữ .NET Core và SQL Server.
- Có hiểu biết về RESTful API.
- Ưu tiên các bạn có thể làm việc full-time.
- Có thể onsite tại khách hàng khi dự án yêu cầu.

## Quyền lợi và chế độ

- Được đào tạo on-job training bởi các Technical Leader giàu kinh nghiệm.
- Được tham gia các dự án thực tế quy mô lớn.
- Có cơ hội tiếp cận các công nghệ hiện đại về Backend, Cloud, Microservices.
- Trải nghiệm các hoạt động và văn hóa FPT.
- Có cơ hội ký hợp đồng CTV hoặc chính thức.

## Hình ảnh tuyển dụng FPT IS

<div class="job-slider" id="jobSlider">
  <div class="job-slider__track">
    <img src="/img/job/702309472_1510625723930332_818028788997912363_n.jpg" alt="FPT IS tuyển dụng 1" loading="lazy">
    <img src="/img/job/713943649_1521387346187503_3764669538033501488_n.jpg" alt="FPT IS tuyển dụng 2" loading="lazy">
    <img src="/img/job/736343340_1548663006793270_757594730268381586_n.jpg" alt="FPT IS tuyển dụng 3" loading="lazy">
    <img src="/img/job/738243993_1549882200004684_2400917750839391419_n.jpg" alt="FPT IS tuyển dụng 4" loading="lazy">
    <img src="/img/job/739276773_1551290126530558_8846830594322638826_n.jpg" alt="FPT IS tuyển dụng 5" loading="lazy">
    <img src="/img/job/754298129_1564871281839109_755221501413981763_n.jpg" alt="FPT IS tuyển dụng 6" loading="lazy">
    <img src="/img/job/774075812_1582795550046682_4667599774584587075_n.jpg" alt="FPT IS tuyển dụng 7" loading="lazy">
  </div>
  <button class="job-slider__btn job-slider__btn--prev" type="button" aria-label="Ảnh trước">&#10094;</button>
  <button class="job-slider__btn job-slider__btn--next" type="button" aria-label="Ảnh sau">&#10095;</button>
  <div class="job-slider__dots"></div>
</div>

<style>
.job-slider{position:relative;max-width:720px;margin:1.5rem auto;border-radius:10px;overflow:hidden;background:#111}
.job-slider__track{display:flex;overflow-x:auto;scroll-snap-type:x mandatory;scroll-behavior:smooth;scrollbar-width:none}
.job-slider__track::-webkit-scrollbar{display:none}
.job-slider__track img{flex:0 0 100%;width:100%;max-height:720px;object-fit:contain;scroll-snap-align:center;margin:0;display:block}
.job-slider__btn{position:absolute;top:50%;transform:translateY(-50%);border:0;width:40px;height:40px;border-radius:50%;background:rgba(0,0,0,.45);color:#fff;font-size:18px;cursor:pointer}
.job-slider__btn:hover{background:rgba(0,0,0,.7)}
.job-slider__btn--prev{left:10px}
.job-slider__btn--next{right:10px}
.job-slider__dots{position:absolute;bottom:10px;left:0;right:0;display:flex;justify-content:center;gap:6px}
.job-slider__dots button{width:9px;height:9px;padding:0;border:0;border-radius:50%;background:rgba(255,255,255,.5);cursor:pointer}
.job-slider__dots button.active{background:#f37021}
</style>

<script>
(function () {
  var root = document.getElementById('jobSlider');
  if (!root) return;
  var track = root.querySelector('.job-slider__track');
  var slides = track.querySelectorAll('img');
  var dotsBox = root.querySelector('.job-slider__dots');
  var current = 0, timer = null;

  slides.forEach(function (_, i) {
    var d = document.createElement('button');
    d.type = 'button';
    d.setAttribute('aria-label', 'Ảnh ' + (i + 1));
    d.addEventListener('click', function () { go(i); restart(); });
    dotsBox.appendChild(d);
  });
  var dots = dotsBox.querySelectorAll('button');

  function mark(i) {
    current = i;
    dots.forEach(function (d, k) { d.classList.toggle('active', k === i); });
  }
  function go(i) {
    i = (i + slides.length) % slides.length;
    track.scrollTo({ left: i * track.clientWidth });
    mark(i);
  }
  function restart() {
    clearInterval(timer);
    timer = setInterval(function () { go(current + 1); }, 4000);
  }

  root.querySelector('.job-slider__btn--prev').addEventListener('click', function () { go(current - 1); restart(); });
  root.querySelector('.job-slider__btn--next').addEventListener('click', function () { go(current + 1); restart(); });
  track.addEventListener('scroll', function () {
    var i = Math.round(track.scrollLeft / track.clientWidth);
    if (i !== current) mark(i);
  });
  root.addEventListener('mouseenter', function () { clearInterval(timer); });
  root.addEventListener('mouseleave', restart);

  mark(0);
  restart();
})();
</script>

## Nguồn tham khảo

- [Việc làm FPT IS trên ITviec](https://itviec.com/companies/fpt-is/jobs)
- [FPT IS Tech Careers – Job Fair Hà Nội](https://techcareers.fis.com.vn/jobfairhn)
- [Trang tuyển dụng FPT IS](https://careers.fptis.com/jobs)
    + [.Net Backend Developer Intern](https://careers.fptis.com/vi/jobs/yJk80P)
    + [Thực tập sinh DevOps](https://careers.fptis.com/vi/jobs/qzVvQq)
    + [Business Analyst Intern](https://careers.fptis.com/vi/jobs/P9JLgR)
    + [ERP Consultant Intern](https://careers.fptis.com/vi/jobs/PwKxeP)
