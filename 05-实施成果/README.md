[classflow-cloud.js](https://github.com/user-attachments/files/36806493/classflow-cloud.js)
[classflow.js](https://github.com/user-attachments/files/36806505/classflow.js)[A4本地测试.js](https://github.com/user-attachments/files/36806512/A4.js)const fs = require('fs');
const vm = require('vm');
const path = require('path');
const context = {
  window: {},
  document: { addEventListener: function(){} },
  console,
  setTimeout, clearTimeout,
  Blob: global.Blob,
  URL: global.URL,
  Number, Math, String, Array, Promise, Date, JSON, RegExp, Error, isFinite, parseInt
};
vm.createContext(context);
vm.runInContext(fs.readFileSync(path.join(__dirname, 'classflow.js'),'utf8'), context);
const calc = context.window.ClassFlow.calculateAnswerStats;
const sample = [
 {display_name:'虚拟同学甲', choice:0},
 {display_name:'虚拟同学乙', choice:1},
 {display_name:'虚拟同学丙', choice:1},
 {display_name:'虚拟同学丁', choice:3},
 {display_name:'异常记录', choice:8}
];
const got = calc(sample, 1);
const expected = {counts:[1,2,0,1],total:4,correct:2,accuracy:50};
if (JSON.stringify(got) !== JSON.stringify(expected)) throw new Error('统计计算失败: '+JSON.stringify(got));
const empty = calc([], 1);
if (empty.total !== 0 || empty.accuracy !== null) throw new Error('空数据处理失败');
const noAnswer = calc(sample, null);
if (noAnswer.correct !== null || noAnswer.accuracy !== null) throw new Error('缺少正确答案时应不计算正确率');
console.log('A4本地统计单元测试通过:', JSON.stringify(got));
console.log('A4空数据测试通过:', JSON.stringify(empty));
console.log('A4无正确答案保护测试通过:', JSON.stringify(noAnswer));
