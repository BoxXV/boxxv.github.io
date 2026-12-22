---
layout: post
categories: ["Web & Frontend"]
title: "Lựa chọn framework JavaScript phù hợp: Astro, React, Vue, Svelte hay Angular?"
subtitle: "Chọn theo loại sản phẩm, đội ngũ và thời gian bảo trì, kèm số đo kích thước JavaScript của cùng một ứng dụng"
date: 2026-12-22 10:00:00 +0700
toc_h3: true
tags:
- JavaScript
- Framework
- Front-End
- Astro
- React
- Vue
- Svelte
- Angular
series: "JavaScript Framework"
series_order: 1
---

> Không có framework tốt nhất cho mọi dự án, nhưng thường có một lựa chọn hợp lý nhất cho dự án **của bạn**. Bài này so sánh Astro, React, Vue, Svelte, Angular và vài lựa chọn khác, rồi đưa ra cách chọn theo từng bước. Phiên bản và số liệu được kiểm tra ngày 22/12/2026. Phần kích thước JavaScript là số tự đo trên một ứng dụng rất nhỏ, chỉ nên dùng để tham khảo.

## Chọn nhanh theo nhu cầu

| Bạn cần làm | Nên bắt đầu với | Lý do chính |
|---|---|---|
| Blog, landing page, website giới thiệu, tài liệu | **Astro** | Mặc định chỉ gửi HTML, thêm JavaScript cho phần cần tương tác |
| Ứng dụng web lớn, cần dễ tuyển người | **React** (Next.js) | Hệ sinh thái và cộng đồng lớn nhất |
| Ứng dụng vừa và nhỏ, đội mới học framework | **Vue** (Nuxt) | Cú pháp gần HTML, thư viện chính thức đầy đủ |
| Ứng dụng cần nhẹ, đội nhỏ và chủ động | **Svelte** (SvelteKit) | Code ngắn, ít JavaScript gửi xuống trình duyệt |
| Hệ thống nội bộ lớn, nhiều đội, bảo trì lâu năm | **Angular** | Cấu trúc thống nhất, có sẵn gần đủ công cụ |
| Thêm vài tương tác vào trang do server dựng sẵn | **Alpine.js** hoặc **htmx** | Không cần dựng cả một ứng dụng front-end |

Nếu đội đã thạo một framework và framework đó đáp ứng được yêu cầu, hãy dùng tiếp. Lợi ích của việc đổi công cụ hiếm khi bù được chi phí học lại và viết lại.

## Phân biệt ba lớp trước khi so sánh

Nhiều bài đặt Astro cạnh React như hai lựa chọn loại trừ nhau. Thực ra chúng nằm ở hai lớp khác nhau và có thể dùng chung.

| Lớp | Làm gì | Ví dụ |
|---|---|---|
| **Thư viện / framework UI** | Dựng component, cập nhật giao diện khi dữ liệu đổi | React, Vue, Svelte, Angular, Solid, Preact |
| **Meta-framework** | Thêm định tuyến, render phía server, build, lấy dữ liệu | Next.js (React), Nuxt (Vue), SvelteKit (Svelte) |
| **Framework web hướng nội dung** | Dựng trang HTML, nhúng component của nhiều framework UI | Astro |

Angular là trường hợp riêng: định tuyến, form, HTTP client và render phía server đều nằm trong bộ công cụ chính thức, nên không cần một meta-framework tách rời.

Vì vậy, câu hỏi thực tế thường là hai câu: "trang này chủ yếu là **nội dung** hay **ứng dụng**?", rồi mới đến "phần tương tác viết bằng gì?".

Một vài thuật ngữ dùng trong bài:

- **SPA (Single Page Application)**: trình duyệt tải JavaScript rồi tự dựng giao diện.
- **SSR (Server-Side Rendering)**: server dựng HTML cho mỗi request.
- **SSG (Static Site Generation)**: dựng sẵn HTML lúc build.
- **Hydration**: gắn JavaScript vào HTML có sẵn để trang tương tác được.

## Từng framework

### Astro

Phiên bản hiện tại: **Astro 7.5**. Từ tháng 1/2026, công ty phát triển Astro thuộc Cloudflare.

Astro dựng trang thành HTML và mặc định không gửi JavaScript của component xuống trình duyệt. Phần cần tương tác được đánh dấu thành **island** bằng các chỉ thị như `client:load` hay `client:visible`, và chỉ phần đó mới được hydrate. Island có thể viết bằng React, Vue, Svelte, Solid hoặc Preact.

- **Hợp với:** blog, tài liệu, website doanh nghiệp, landing page, trang danh mục sản phẩm.
- **Điểm mạnh:** trang nhẹ ngay từ đầu, viết nội dung bằng Markdown thuận tiện, không khóa vào một framework UI.
- **Hạn chế:** không phải lựa chọn tự nhiên cho dashboard hay ứng dụng mà gần như cả màn hình đều tương tác. Khi nhiều island phải chia sẻ trạng thái, code phức tạp hơn một SPA thông thường.
- **Lưu ý:** trộn nhiều framework UI trong một trang là làm được, nhưng người dùng phải tải runtime của từng framework. Nên chọn **một** framework cho island, trừ lúc đang chuyển đổi dần hệ thống cũ. Astro không có gói tích hợp Angular chính thức.

Bài chi tiết về Astro: [Astro - Web Framework Jamstack thay thế WordPress]({% post_url 2026-10-29-astro-web-framework-jamstack-thay-the-wordpress %}).

### React

Phiên bản hiện tại: **React 19.3**, **Next.js 16.5**.

React chỉ lo phần giao diện. Định tuyến, quản lý trạng thái và lấy dữ liệu do bạn chọn thêm, hoặc dùng một meta-framework như Next.js.

- **Hợp với:** ứng dụng lớn, sản phẩm cần tuyển người thường xuyên, đội muốn dùng chung kiến thức với React Native.
- **Điểm mạnh:** nhiều thư viện, tài liệu và lập trình viên nhất. Các công cụ AI tạo giao diện như v0 cũng xuất ra React.
- **Hạn chế:** có quá nhiều cách làm cùng một việc, nên đội phải tự đặt quy ước. Server Components giúp giảm JavaScript phía client nhưng thêm một mô hình tư duy mới phải học. Runtime cũng nặng hơn Vue và Svelte.
- **Lưu ý bảo mật:** tháng 12/2025, React công bố lỗ hổng **CVE-2025-55182** (React2Shell, điểm CVSS 10.0), cho phép thực thi mã từ xa trên server dùng React Server Components. Ứng dụng React chỉ chạy phía client không bị ảnh hưởng. Bài học chung là khi framework chạy cả trên server, việc cập nhật bản vá phải được coi như cập nhật back-end.

### Vue

Phiên bản hiện tại: **Vue 3.5**, **Nuxt 4.7**. Vue 3.6 với **Vapor Mode** (biên dịch thẳng ra thao tác DOM, bỏ virtual DOM) vẫn là bản release candidate, chưa nên dùng cho production.

Mỗi component Vue là một file gồm template, script và style, gần với cách viết HTML truyền thống.

- **Hợp với:** ứng dụng vừa và nhỏ, trang quản trị, đội có nền HTML/CSS hoặc back-end đang chuyển sang làm front-end.
- **Điểm mạnh:** dễ học, có router và thư viện quản lý trạng thái chính thức nên ít phải tranh luận về công cụ. Có thể thêm dần vào trang có sẵn.
- **Hạn chế:** ít thư viện bên thứ ba hơn React. Tài liệu cũ về Vue 2 và Options API còn nhiều, người mới dễ học nhầm cách viết cũ.

### Svelte

Phiên bản hiện tại: **Svelte 5**, **SvelteKit 3**.

Svelte chuyển phần lớn công việc sang lúc biên dịch: component được dịch thành JavaScript thao tác trực tiếp lên DOM, không dùng virtual DOM. Từ Svelte 5, trạng thái được khai báo bằng **runes** như `$state` và `$derived`.

- **Hợp với:** ứng dụng cần tải nhanh, widget nhúng vào trang khác, island trong Astro, đội nhỏ.
- **Điểm mạnh:** code ngắn, ít JavaScript, được người dùng yêu thích (xem bảng khảo sát bên dưới).
- **Hạn chế:** cộng đồng và số thư viện nhỏ hơn, khó tuyển người có sẵn kinh nghiệm hơn. SvelteKit 3 còn mới, cần kiểm tra thư viện đi kèm trước khi nâng cấp.

### Angular

Phiên bản hiện tại: **Angular 22.3**.

Angular là framework trọn bộ do Google phát triển, dùng TypeScript và có cách tổ chức code rõ ràng, trong đó có dependency injection. Nếu ấn tượng của bạn về Angular dừng ở vài năm trước thì nên xem lại: standalone component là mặc định, signals đã ổn định, dự án mới không còn cần Zone.js (từ bản 21), và Signal Forms ổn định từ bản 22.

- **Hợp với:** hệ thống doanh nghiệp, ngân hàng, ERP, dự án nhiều đội cùng làm và bảo trì nhiều năm.
- **Điểm mạnh:** các dự án Angular có cấu trúc giống nhau, người mới vào đội dễ định hướng. Lịch phát hành và thời hạn hỗ trợ rõ ràng. Lập trình viên .NET hoặc Java thường thấy quen thuộc.
- **Hạn chế:** nhiều khái niệm phải học trước khi làm việc hiệu quả, quá nặng cho website nhỏ.

### Các lựa chọn khác

| Tên | Đặc điểm | Khi nào cân nhắc |
|---|---|---|
| **Solid** | Cú pháp JSX giống React nhưng dùng signals, không có virtual DOM. Bản 2.0 ổn định từ tháng 11/2026 | Thích JSX, cần cập nhật giao diện dày đặc, chấp nhận hệ sinh thái nhỏ và mới đổi phiên bản lớn |
| **Preact** | API gần giống React, runtime rất nhỏ | Widget nhúng, island, trang cần giữ JavaScript thật ít |
| **Alpine.js** | Thêm tương tác bằng thuộc tính ngay trong HTML | Menu, tab, dropdown trên trang tĩnh |
| **htmx** | Server trả về mảnh HTML, trình duyệt thay vào trang | Đội back-end Django, Laravel, ASP.NET muốn viết ít JavaScript |
| **Qwik** | "Resumability": trang chạy tiếp từ HTML của server thay vì hydrate lại | Muốn thử nghiệm hướng tối ưu thời gian khởi động |

## Cùng một bộ đếm, bốn cách viết

Đoạn code dưới đây chỉ để cảm nhận cú pháp. Astro không có trong danh sách vì phần tương tác của Astro dùng lại chính các component này.

**React**

```jsx
import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>Đã bấm {count} lần</button>;
}
```

**Vue**

{% raw %}
```vue
<script setup>
import { ref } from 'vue';
const count = ref(0);
</script>

<template>
  <button @click="count++">Đã bấm {{ count }} lần</button>
</template>
```
{% endraw %}

**Svelte**

```svelte
<script>
  let count = $state(0);
</script>

<button onclick={() => count++}>Đã bấm {count} lần</button>
```

**Angular**

{% raw %}
```typescript
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-counter',
  template: `<button (click)="increase()">Đã bấm {{ count() }} lần</button>`,
})
export class Counter {
  count = signal(0);
  increase() {
    this.count.update((n) => n + 1);
  }
}
```
{% endraw %}

## So sánh bằng số liệu

### Mức độ phổ biến và yêu thích

Số liệu từ khảo sát Stack Overflow 2026, dẫn lại theo trang tổng hợp CommandLinux. **Muốn dùng tiếp** là tỷ lệ người đang dùng và muốn tiếp tục dùng (admired).

| Công nghệ | Đang dùng | Muốn dùng tiếp |
|---|---:|---:|
| React | 41,5% | 46,7% |
| Next.js | 20,6% | 39,3% |
| Vue | 17,2% | 47,2% |
| Angular | 16,0% | 42,1% |
| Svelte | 7,8% | 59,4% |
| Astro | 6,2% | 58,8% |
| SvelteKit | 5,6% | 64,4% |
| Nuxt | 4,4% | 46,5% |

React bỏ xa phần còn lại về số người dùng, còn Svelte và Astro được người dùng đánh giá cao hơn. Khảo sát State of JavaScript 2025 cũng cho thấy khoảng cách này: Astro dẫn đầu nhóm meta-framework về mức hài lòng, hơn Next.js 39 điểm phần trăm.

Cần đọc các con số này cẩn thận. Mỗi khảo sát có nhóm người trả lời khác nhau, ví dụ React đạt 83,6% ở State of JavaScript 2025 nhưng chỉ 44,7% ở Stack Overflow cùng năm. Người dùng framework ít phổ biến thường tự chọn nó, nên tỷ lệ hài lòng cũng dễ cao hơn framework do công ty chỉ định.

### Kích thước JavaScript đo thử

Các bài so sánh đưa ra số rất khác nhau, ví dụ Svelte có nơi ghi 1,6 KB, nơi khác ghi 5 đến 10 KB. Vì vậy, bài này tự đo: viết cùng một ứng dụng **Todo** (thêm, đánh dấu xong, xóa, đếm việc còn lại), build production bằng cấu hình mặc định, rồi mở bằng Chromium và cộng các file JavaScript được tải.

| Cách làm | Trước nén (KB) | Sau gzip (KB) |
|---|---:|---:|
| Astro, trang tĩnh không tương tác | 0 | 0 |
| Preact 11.3 | 14,3 | 6,1 |
| Svelte 5.63 | 41,7 | 16,3 |
| Astro + island Svelte | 43,4 | 17,2 |
| Vue 3.5 | 67,7 | 26,3 |
| Angular 22.3 (có FormsModule, không router) | 170,7 | 53,5 |
| React 19.3 | 219,2 | 67,6 |
| Astro + island React | 221,0 | 69,0 |

Ba điều rút ra:

1. **Astro không làm React nhẹ đi.** Trang có một island React vẫn tải runtime React. Lợi ích của Astro nằm ở những trang không cần island, hoặc island chỉ tải khi cuộn tới.
2. **Angular không còn là lựa chọn nặng nhất** trong phép đo này. Dự án thật có thêm router và thư viện giao diện nên con số sẽ khác.
3. **Đây là chi phí khởi điểm.** Khi ứng dụng lớn lên, code của bạn và thư viện bên thứ ba thường quyết định kích thước nhiều hơn runtime.

Giới hạn của phép đo: ứng dụng rất nhỏ, chỉ đo dung lượng tải, không đo tốc độ chạy. Hai trang Astro có island còn kèm khoảng 5 KB script nhúng trong HTML (trước nén), chưa tính vào bảng.

### So sánh định tính

Đây là đánh giá tổng hợp, không phải số đo.

| Tiêu chí | Astro | React | Vue | Svelte | Angular |
|---|---|---|---|---|---|
| Độ dễ học | Dễ | Trung bình | Dễ | Dễ đến trung bình | Khó hơn |
| Hệ sinh thái | Khá, dùng được component của framework khác | Lớn nhất | Lớn | Nhỏ hơn | Lớn, thiên về doanh nghiệp |
| Mức định hướng sẵn | Cao cho website nội dung | Thấp nếu không có meta-framework | Trung bình | Trung bình | Cao |
| Tuyển dụng | Tuyển người biết React/Vue rồi học thêm | Dễ nhất | Khá | Khó hơn | Khá, tập trung ở doanh nghiệp |
| Website nội dung | Rất hợp | Được, qua Next.js | Được, qua Nuxt | Được, qua SvelteKit | Ít hợp |
| Ứng dụng nhiều tương tác | Ít hợp | Rất hợp | Rất hợp | Rất hợp | Rất hợp |

## Cách chọn theo từng bước

```mermaid
flowchart TD
    A([Bắt đầu]) --> B{Trang chủ yếu là<br/>nội dung để đọc?}
    B -->|Có| C[Astro]
    C --> D{Có phần tương tác<br/>phức tạp?}
    D -->|Không| E[Chỉ Astro<br/>hoặc thêm Alpine.js]
    D -->|Có| F[Island bằng framework<br/>đội đã biết]
    B -->|Không, là ứng dụng| G{Đội đã thạo<br/>framework nào chưa?}
    G -->|Rồi, và vẫn đáp ứng| H[Dùng tiếp framework đó]
    G -->|Chưa| I{Ưu tiên lớn nhất?}
    I -->|Tuyển người, thư viện| J[React + Next.js]
    I -->|Học nhanh, dễ tiếp cận| K[Vue + Nuxt]
    I -->|Nhẹ, đội nhỏ| L[Svelte + SvelteKit]
    I -->|Quy ước chặt, nhiều đội| M[Angular]
```

1. **Xác định loại sản phẩm.** Nếu người dùng chủ yếu đọc, hãy bắt đầu từ Astro. Nếu người dùng đăng nhập và thao tác liên tục, hãy chọn framework ứng dụng.
2. **Xem đội đang biết gì.** Một đội thạo Vue thường giao hàng bằng Vue nhanh hơn bằng React, dù React phổ biến hơn.
3. **Ước lượng thời gian sống.** Sản phẩm chạy 5 đến 10 năm cần ưu tiên khả năng tuyển người, lịch hỗ trợ và lộ trình nâng cấp. Dự án vài tháng có thể ưu tiên tốc độ làm.
4. **Tìm ràng buộc thật.** Ví dụ: phải chạy tốt trên điện thoại yếu, phải có SEO, phải nhúng vào hệ thống cũ, hoặc thư viện bắt buộc chỉ hỗ trợ React.
5. **Làm thử một màn hình khó nhất.** Chọn hai ứng viên, dành một đến hai ngày cho mỗi bên, dùng dữ liệu và thư viện thật. Cách này cho biết nhiều hơn mọi bảng so sánh.
6. **Ghi lại lý do chọn.** Một trang ngắn nêu phương án, lý do và điều kiện xem xét lại sẽ giúp đội không phải tranh luận lại từ đầu.

### Vài tình huống cụ thể

| Tình huống | Gợi ý |
|---|---|
| Website công ty có tin tức và form liên hệ | Astro, form dùng HTML thường hoặc một island nhỏ |
| Trang tài liệu kỹ thuật | Astro Starlight; Docusaurus nếu đội dùng React ([xem hướng dẫn]({% post_url 2026-11-15-website-tai-lieu-ky-thuat-doanh-nghiep-1-tong-quan %})) |
| Phần mềm quản lý kho, ERP nội bộ | Angular nếu nhiều đội và back-end .NET/Java; Vue hoặc React nếu đội nhỏ |
| Sản phẩm SaaS của startup | React + Next.js nếu cần tuyển nhanh; SvelteKit nếu đội nhỏ và đã thích Svelte |
| Cửa hàng trực tuyến | Astro nếu chủ yếu là trang sản phẩm; Next.js hoặc Nuxt nếu nhiều cá nhân hóa |
| Thêm tương tác vào site Django hoặc ASP.NET có sẵn | htmx hoặc Alpine.js, chưa cần framework lớn |
| Người mới học để đi làm | JavaScript và TypeScript nền tảng trước, sau đó chọn framework xuất hiện nhiều nhất trong tin tuyển dụng ở nơi bạn muốn làm |

## Những sai lầm hay gặp

- **Chọn theo benchmark.** Các bài đo cập nhật hàng nghìn dòng bảng ít giống ứng dụng thật. Ảnh lớn, script quảng cáo và truy vấn chậm thường ảnh hưởng nhiều hơn.
- **Dùng SPA cho trang chỉ để đọc.** Người dùng phải chờ JavaScript chạy xong mới thấy nội dung, SEO cũng khó hơn.
- **Nghĩ rằng React kém SEO.** Vấn đề nằm ở cách render, không ở thư viện. React, Vue, Svelte và Angular đều có SSR hoặc SSG.
- **Viết lại toàn bộ vì framework mới hấp dẫn hơn.** Nếu cần đổi, hãy chuyển từng trang hoặc từng phần.
- **Bỏ qua việc cập nhật.** Framework có phần chạy trên server cần được theo dõi bản vá bảo mật thường xuyên.
- **Dùng bản thử nghiệm cho production** chỉ vì số liệu hiệu năng đẹp.

## Kết luận

- Trang thiên về nội dung: bắt đầu với **Astro**.
- Ứng dụng web và chưa có ràng buộc gì đặc biệt: **React** là lựa chọn ít rủi ro về nhân sự và thư viện.
- Muốn dễ học và cân bằng: **Vue**. Muốn nhẹ và gọn: **Svelte**. Muốn quy ước thống nhất cho tổ chức lớn: **Angular**.
- Các framework đang học hỏi lẫn nhau, đặc biệt quanh signals và việc giảm JavaScript phía client. Vì vậy kỹ năng của đội và khả năng bảo trì thường quan trọng hơn chênh lệch kỹ thuật.

Bài cũ cùng chủ đề (2022): [Angular vs React vs Vue! Nên chọn Framework nào?]({% post_url 2022-08-16-angular-vs-vue-vs-react %}).

## Nguồn tham khảo

- [Choosing the Right JavaScript Framework in 2026 – Vero Scale](https://veroscale.au/insights/astro-svelte-performance-benchmarks/)
- [What Is the Best Framework for Web Development – Creatricx](https://creatricx.com/what-is-the-best-framework-for-web-development/)
- [Astro and the Modern Frontend Landscape – Schousboe, Medium](https://medium.com/@Schousboe/astro-and-the-modern-frontend-landscape-0400487d8fd6)
- [Why Astro? – Astro Docs](https://docs.astro.build/en/concepts/why-astro/)
- [Frontend Framework Market Share (số liệu Stack Overflow 2026) – CommandLinux](https://commandlinux.com/statistics/frontend-framework-market-share-react-vue-svelte-angular/)
- [Stack Overflow Developer Survey 2025](https://survey.stackoverflow.co/2025/technology/)
- [Meta-Frameworks – State of JavaScript 2025](https://2025.stateofjs.com/en-US/libraries/meta-frameworks/)
- [State of JavaScript 2025 – InfoQ](https://www.infoq.com/news/2026/03/state-of-js-survey-2025)
- [Critical Security Vulnerability in React Server Components – React](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)
- [What's New in Front-End: December 2026 – DEV Community](https://dev.to/digitechgenai/whats-new-in-front-end-december-2026-j9n)
- [6 Best JavaScript Frameworks for 2026 – Strapi](https://strapi.io/blog/best-javascript-frameworks)
- [Angular vs Vue – Hicron Software](https://hicronsoftware.com/blog/angular-vs-vue/)
- [Solid 2.0 reaches stable – AlternativeTo](https://alternativeto.net/news/2026/11/solid-2-0-reaches-stable-after-five-years-rebuilding-async-into-its-reactive-core/)
