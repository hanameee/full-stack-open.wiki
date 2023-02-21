# [0.a - General info](https://fullstackopen.com/en/part0/general_info)

## 코스 설명

> This course is an introduction to modern web development with JavaScript. The main focus is on **single-page applications** implemented with **React** and supporting them with **RESTful** and **GraphQL** web services implemented with **Node.js**. The course also has parts on **TypeScript**, **React Native**, and **Continuous integration**.

SPA를 만들며 React, RESTful, GraphQL, Node.jS, TypeScript, RN, CI를 골고루 다뤄볼 수 있는 강의이다.

## Prerequisites

> Participants are expected to have good programming skills, basic knowledge of web programming and databases, and know the basics of the Git version control system.

프로그래밍 능력과, 웹 프로그래밍, DB, Git 버전컨트롤 시스템에 대한 기본적인 이해가 필요하다.

# [0-b. General info](https://fullstackopen.com/en/part0/fundamentals_of_web_apps)

## Traditional web applications

옛날 웹 앱에서는 서버가 HTML을 form 했다. 어떻게?

* server directory에 static text로 저장되어 있든지
* db의 데이터를 사용해서 dynamic하게 form 하든지

옛날 옛적의 브라우저는 "dumb"해서, 브라우저는 그저 서버에 HTML을 요청할 뿐이고 어플리케이션 로직은 전부 서버에서 담당했다.

## Document Object Model or DOM

> Document Object Model, or [DOM](https://en.wikipedia.org/wiki/Document_Object_Model), is an Application Programming Interface (API) that enables programmatic modification of the element trees corresponding to web pages.

DOM = **API**이다. Web page에 상응하는 element tree를 프로그래밍적으로 수정할 수 있게 해주는 API. (= HTML에 대한 **인터페이스**)

## AJAX

2000년대 초반의 웹 기술의 정수 = [AJAX](https://en.wikipedia.org/wiki/Ajax_(programming)) 

> [AJAX](https://en.wikipedia.org/wiki/Ajax_(programming)) (Asynchronous JavaScript and XML) is a term introduced in February 2005 on the back of advancements in browser technology to describe a new revolutionary approach that enabled the fetching of content to web pages using JavaScript included within the HTML, without the need to rerender the page.

페이지 새로고침 없이 JS를 사용해 content를 (**비동기적으로**) fetch 해올 수 있는 방법론!

기초적인 예시는 XMLHttpRequest의 onreadystatechange 이벤트 핸들러를 사용, 콜백 함수에서 특정 작업을 해주는 방식으로 동작. [참고 mdn](https://developer.mozilla.org/en-US/docs/Web/Guide/AJAX/Getting_Started)

## Single page app

> SPA-style websites don't fetch all of their pages separately from the server like our sample application does, but instead comprise only one HTML page fetched from the server, the contents of which are manipulated with JavaScript that executes in the browser.

최근 몇년새 등장한 SPA-style website.

서버에서는 단 1개의 HTML 페이지만 fetch 해오고, 나머지는 전부 JS!

## JavaScript-libraries

전통적인 스타일의 웹 개발 시절에는 jQuery가 대세. 크로스 브라우징이 용이했기 때문! 하지만 JS의 발전과 브라우저들이 어느정도 통일된 인터페이스를 제공하면서 바이바이.

SPA 등장 후엔 BackboneJS > AngularJS 그리고 춘추전국을 거쳐 **React**의 시대가 왔다.

## JavaScript fatigue

> The world of JavaScript develops fast, which brings its own set of challenges. Tools, libraries and the language itself are under constant development. Some are starting to get tired of the constant change, and have coined a term for it: JavaScript fatigue. See [How to Manage JavaScript Fatigue on auth0](https://auth0.com/blog/how-to-manage-javascript-fatigue/) or [JavaScript fatigue on Medium](https://medium.com/@ericclemmons/javascript-fatigue-48d4011b6fc4).

JS 언어 그 자체와 웹개발을 둘러싼 생태계가 어찌나 빠르게 바뀌는지, **Javascript Fatigue**란 단어가 유행할 정도. 하핫

## Reference

전통적인 클라이언트-서버 모델의 웹에서 -> SPA까지의 발전에 이르기까지의 역사는 [TECH CONCERT: FRONT END 2019 - 빠르게 훑어보는 웹 개발 트렌드](https://www.youtube.com/watch?v=BXOH9b177ho) 이 영상이 아주 정리가 잘 되어 있다. 강추.


