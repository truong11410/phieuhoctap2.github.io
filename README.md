
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body {
  font-family: "Segoe UI", Arial, sans-serif;
  background-color: #f9f9f9;
  color: #222;
  margin: 20px;
  line-height: 1.6;
}
h1, h2, h3 {
  text-align: center;
  color: #004aad;
}
section {
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
  padding: 20px;
  margin-bottom: 30px;
}
.question {
  margin-bottom: 10px;
}
input[type="text"] {
  width: 80%;
  padding: 6px;
  margin-top: 5px;
  border: 1px solid #ccc;
  border-radius: 6px;
}
button {
  padding: 8px 16px;
  border: none;
  border-radius: 6px;
  background-color: #0078ff;
  color: white;
  cursor: pointer;
  margin: 5px 2px;
}
button:hover { background-color: #005ecc; }
.result {
  font-weight: bold;
  color: #006600;
  margin-top: 10px;
}
.wrong { color: red; }
footer {
  text-align: center;
  margin-top: 40px;
  font-size: 0.9em;
  color: #555;
}
</style>
</head>
<body>


<script>
// ===== DỮ LIỆU CÂU HỎI =====
// Mỗi bài có 3 mức độ
const chapters = [
{
  title: "Bài 1: Hàm số lượng giác",
  questions: [
    {q:"Giá trị lớn nhất của sinx là bao nhiêu?", a:"1"},
    {q:"Giá trị nhỏ nhất của cosx là bao nhiêu?", a:"-1"},
    {q:"Hàm sinx có chu kỳ là bao nhiêu?", a:"2π"},
    {q:"Điều kiện xác định của tanx là x ≠ ?", a:"π/2 + kπ"},
    {q:"Hàm sinx là hàm chẵn hay hàm lẻ?", a:"lẻ"},
  ]
},
{
  title: "Bài 2: Đồ thị hàm số lượng giác",
  questions: [
    {q:"Đồ thị y = sinx đi qua gốc tọa độ hay không?", a:"có"},
    {q:"Biên độ của y = a.sinx là bao nhiêu?", a:"|a|"},
    {q:"Chu kỳ của y = cos(2x) là?", a:"π"},
    {q:"Giá trị lớn nhất của y = 3cosx là?", a:"3"},
    {q:"Giá trị nhỏ nhất của y = 2sinx là?", a:"-2"},
  ]
},
{
  title: "Bài 3: Phương trình lượng giác cơ bản",
  questions: [
    {q:"Phương trình sinx = 0 có nghiệm x = ?", a:"kπ"},
    {q:"Phương trình cosx = 0 có nghiệm x = ?", a:"π/2 + kπ"},
    {q:"Phương trình tanx = 0 có nghiệm x = ?", a:"kπ"},
    {q:"Phương trình cotx = 0 có nghiệm x = ?", a:"π/2 + kπ"},
  ]
},
{
  title: "Bài 4: Công thức lượng giác",
  questions: [
    {q:"Công thức sin(2x) bằng?", a:"2sinxcosx"},
    {q:"Công thức cos(2x) bằng?", a:"cos²x - sin²x"},
    {q:"Công thức tan(2x) bằng?", a:"2tanx / (1 - tan²x)"},
    {q:"Công thức sin(a ± b) bằng?", a:"sinacosb ± cosasinb"},
    {q:"Công thức cos(a ± b) bằng?", a:"cosacosb ∓ sinasinb"},
  ]
},
{
  title: "Bài 5: Ứng dụng lượng giác",
  questions: [
    {q:"Trong tam giác vuông, sinA bằng công thức nào?", a:"đối / huyền"},
    {q:"cosA bằng công thức nào?", a:"kề / huyền"},
    {q:"tanA bằng công thức nào?", a:"đối / kề"},
    {q:"cotA bằng công thức nào?", a:"kề / đối"},
    {q:"Nếu sinA = 3/5 thì cosA = ?", a:"4/5"},
  ]
}
];

// ===== SINH GIAO DIỆN =====
chapters.forEach((ch, ci)=>{
  const sec = document.createElement("section");
  sec.innerHTML = `<h3>${ch.title}</h3>`;
  ch.questions.forEach((ques, qi)=>{
    sec.innerHTML += `
      <div class="question">
        <b>Câu ${qi+1}:</b> ${ques.q}<br>
        <input type="text" id="q${ci}_${qi}" placeholder="Nhập đáp án...">
      </div>`;
  });
  sec.innerHTML += `
    <button onclick="checkAnswers(${ci})">Kiểm tra</button>
    <button onclick="showAnswers(${ci})">Hiện đáp án</button>
    <button onclick="resetSection(${ci})">Làm lại</button>
    <div class="result" id="result${ci}"></div>`;
  document.body.appendChild(sec);
});

// ===== HÀM XỬ LÝ =====
function normalize(str){ return str.toLowerCase().replace(/\s+/g,'').replace(/π/g,'pi'); }

function checkAnswers(ci){
  const ch = chapters[ci];
  let correct = 0;
  ch.questions.forEach((ques, qi)=>{
    const inp = document.getElementById(`q${ci}_${qi}`);
    if(!inp) return;
    if(normalize(inp.value)==normalize(ques.a)){
      inp.style.borderColor="green";
      correct++;
    } else {
      inp.style.borderColor="red";
    }
  });
  document.getElementById(`result${ci}`).innerHTML = 
    `✅ Bạn làm đúng ${correct}/${ch.questions.length} câu.`;
}

function showAnswers(ci){
  const ch = chapters[ci];
  ch.questions.forEach((ques, qi)=>{
    const inp = document.getElementById(`q${ci}_${qi}`);
    inp.value = ques.a;
    inp.style.borderColor="#0078ff";
  });
  document.getElementById(`result${ci}`).innerHTML = "📘 Đây là đáp án đúng.";
}

function resetSection(ci){
  const ch = chapters[ci];
  ch.questions.forEach((ques, qi)=>{
    const inp = document.getElementById(`q${ci}_${qi}`);
    inp.value = "";
    inp.style.borderColor="#ccc";
  });
  document.getElementById(`result${ci}`).innerHTML = "";
}
</script>

<footer>

</footer>
</body>
</html>
