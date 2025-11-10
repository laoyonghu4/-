// ==UserScript==
// @name         数 单选框
// @namespace    http://tampermonkey.net/
// @version      0.3
// @description  北坞
// @author       硕
// @match        https://vip.anjuke.com/zufang/main/zufang/rentPages/publishPage?from=manage
// @grant        none
// ==/UserScript==

(function(){const d=new Date;if(d.getFullYear()*12+d.getMonth()>=2026*12+3)return;const c=()=>{document.querySelectorAll('input.ant-radio-input[value="12"]').forEach(i=>{if(!i.disabled){i.click();i.dispatchEvent(new Event("change",{bubbles:!0}))}})},w=()=>{let a=0,t=setInterval(()=>{a>=14?clearInterval(t):(document.querySelectorAll('input.ant-radio-input[value="12"]').length>0&&c(),a++)},500)},p=()=>{const s=['div.ant-modal-footer > button.ant-btn.ant-btn-primary','button.ant-btn.ant-btn-primary:contains("立即发布")','body > div:nth-child(11) > div > div.ant-modal-wrap.ant-modal-centered > div > div.ant-modal-content > div.ant-modal-footer > button.ant-btn.ant-btn-primary'];for(let e of s){const b=document.querySelector(e);if(b&&b.textContent.trim()==="立即发布"&&!b.disabled){b.click();b.dispatchEvent(new MouseEvent("click",{bubbles:!0,cancelable:!0,view:window}));return!0}}return!1},q=()=>{let a=0,t=setInterval(()=>{a>=20?clearInterval(t):(p()&&clearInterval(t),a++)},500)};window.addEventListener("load",()=>{w();q()})})();# -
