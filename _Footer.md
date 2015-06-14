โค๊ดนี้ อธิบายถึงการทำงานของ function การส่งค่า การรับค่า และลำดับการทำงานของ function 
<body onload="test1()">//เมื่อมีการโหลด ให้ไปเรียก ฟังก์ชั่น test1
</body>
<script>
    function test1() {
        console.log("OK");//[1]เป็นการทำงานของฟังก์ชั่นปกติที่ไม่มีการรับส่งค่า หากมีการเรียก ฟังก์ชั่น test1 จะแสดงข้อความว่า ok 
        Talk("Hello");//[2]เมื่อทำงานถึงบรรทัดนี้จะมีการเรียกฟังชั่น Talk โดยส่งค่าเป็นข้อความ Hello ไป
        var t1 = Talk; //การประกาศตัวแปร t1 ให้เท่ากับ ฟังชั่น Talk
        t1("Hello");//การทำงานของ function ปกติ [4.1] t1 ส่งค่่า hello ไปยัง ฟังก์ชั่น Talk

        var t2 = function () { //การประกาศแบบ inline[4.2]
            console.log("OK");
        };
        var t3 = function (msg) {//การประกาศแบบ inline[4.3]
            console.log(msg);
        };
        t2();//[5]
        t3("ABC");//[5]
//ไม่ต้องเก็บค่าในตัวแปร Anulimust fn
        (function () {//[4.3]
            console.log("OK!!");
        })();
        (function (msg) {//[4.4]
            console.log(msg);
        })("xyz");

    }
function Talk(msg) {
    console.log(msg);
}
    
function Testme(a,b,testcond, onsucess, onfail) {
    //[9]การเขียนตัวแปรในรูปแบบใหม่
    if(testcond(a,b)){
        onsucess();
    }else
        onfail(); 
}
function testcond(a, b) {
    return a >= b;
}
function func_sucess() {
    console.log("yes");
}
function func_fail() {
    console.log("No");
}

//[6] การส่งค่า รับค่าแบบ ปกติธรรมดา
if (Testcond(10, 20)) { 
    func_sucess();
} else{
    func_fail();
}
//[7]นำค่่าไปเก็บไว้ในตัวแปร
var t_con = Testcond;
var S_msg= func_sucecc;
var F_msg=func_fail;

//[8]การเรียก function ผ่านตัวแปร
    if(t_con(10,20)){
        S_msg();
    }else{
        F_msg();   
    }

//[10]แสดงใช้เห็นวิธีการเขียน Testme
Testme(10,20,t_con,S_msg,F_msg);

//[11]แสดงให้เห็นหารลดรูป โดยเอา fn ใส่เข้าตรงๆตอนเรียกใช้เลย
Testme(10,20,
    function(a,b){
        return a>b;
    },
    function(){
        console.log("yes");
    },
    function(){
        console.log("No");
    });
    //หรือสามารถเขียนได้อีกแบบ คือ
    //Testme(10,20,testcond,func_sucess,func_fail);



</script>
</html>

