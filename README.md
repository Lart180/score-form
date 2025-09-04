[score.html](https://github.com/user-attachments/files/22138912/score.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8" />
<title>成绩收集</title>
<meta name="viewport" content="width=device-width,initial-scale=1">
<style>
 body{font-family:-apple-system,BlinkMacSystemFont,"Helvetica Neue",Helvetica,Arial,sans-serif;margin:0;padding:15px;background:#f7f7f7}
 h1{font-size:20px;text-align:center;margin:0 0 15px}
 .card{background:#fff;border-radius:8px;padding:15px;margin-bottom:10px;box-shadow:0 1px 3px rgba(0,0,0,.1)}
 input[type=text],input[type=number]{width:100%;padding:8px;border:1px solid #ccc;border-radius:4px;margin-top:4px;box-sizing:border-box}
 button{padding:8px 12px;border:none;border-radius:4px;color:#fff;background:#007aff;font-size:14px;margin-right:4px}
 .subject{display:flex;align-items:center;margin-bottom:8px}
 .subject input{flex:1;margin:0 4px}
 .subject button{background:#ff3b30}
 #export{background:#34c759}
</style>
</head>
<body>
  <h1>成绩收集表</h1>

  <div class="card">
    <label>学生姓名
      <input type="text" id="name" placeholder="必填">
    </label>
  </div>

  <div id="subjects" class="card"></div>

  <div class="card">
    <button onclick="addSubject()">+ 添加科目</button>
    <button onclick="save()">保存</button>
    <button onclick="exportCSV()" id="export">导出CSV</button>
  </div>

<script>
const subjects = JSON.parse(localStorage.getItem('subjects') || '["语文","数学","英语"]');

function render() {
  const box = document.getElementById('subjects');
  box.innerHTML = '';
  subjects.forEach((s, i) => {
    const div = document.createElement('div');
    div.className = 'subject';
    div.innerHTML = `
      <input type="text" value="${s}" onchange="rename(${i},this.value)">
      <input type="number" placeholder="分数" id="score-${i}">
      <button onclick="remove(${i})">删除</button>
    `;
    box.appendChild(div);
  });
}

function addSubject() {
  subjects.push('新科目');
  render();
}

function rename(i, val) {
  subjects[i] = val;
}

function remove(i) {
  subjects.splice(i, 1);
  render();
}

function save() {
  localStorage.setItem('subjects', JSON.stringify(subjects));
  const data = { 学生: document.getElementById('name').value };
  subjects.forEach((s, i) => data[s] = document.getElementById(`score-${i}`).value || '');
  localStorage.setItem('records', JSON.stringify([...(JSON.parse(localStorage.getItem('records') || '[]')), data]));
  alert('已保存！');
}

function exportCSV() {
  const arr = JSON.parse(localStorage.getItem('records') || '[]');
  if (!arr.length) return alert('暂无数据');
  const header = Object.keys(arr[0]).join(',');
  const csv = arr.map(r => Object.values(r).join(',')).join('\n');
  const blob = new Blob([`${header}\n${csv}`], {type: 'text/csv;charset=utf-8'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = 'scores.csv';
  a.click();
}

render();
</script>
</body>
</html>
