[Quiz.html](https://github.com/user-attachments/files/36208431/Quiz.html)
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Bootstrap demo</title>
    <link
      href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css"
      rel="stylesheet"
      integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB"
      crossorigin="anonymous"
    />
  </head>

  <body>
    <h1>Quiz 1</h1>
    <div class="container">
      <form>
        <div class="row">
          <div class="col-lg-6">
            <div class="mb-3">
              <label for="exampleFormControlInput1" class="form-text" >
                คณะ/สาขาที่ต้องการสมัครเรียน    
                
                <span class="text-danger">*</span>
              </label>
              <select
                class="form-select"
                aria-label="Default select example"
                id="exampleFormControlInput1"
                
              >
                <option selected>เลือก...</option>
                <option value="1">คณะครุศาสตร์</option>
                <option value="2">คณะวิทยาศาสตร์และเทคโนโลยี</option>
                <option value="3">คณะศิลปศาสตร์</option> 
              </select>
              
            </div>
          </div>


          <div class="col-lg-6"></div>
        </div>

        <div class="row">
          <div class="col-lg-6">
               
              <label for="exampleFormControlInput1" class="form-text"> สัญชาติ </label>
                <span class="text-danger">*</span>
              <select
                class="form-select"
                aria-label="Default select example"
                id="exampleSelect"
              >
                <option selected>เลือก...</option>
                <option value="1">ไทย</option>
                <option value="2">อังกฤษ</option>
                <option value="3">ญี่ปุ่น</option>
              </select>
            </div>

             <div class="col-lg-6">
               
              <label for="exampleSelect" class="form-text"> เพศ </label>
                <span class="text-danger">*</span>
              <select
                class="form-select"
                aria-label="Default select example"
                id="exampleSelect"
              >
                <option selected>เลือก...</option>
                <option value="1">ชาย</option>
                <option value="2">หญิง</option>
                <option value="3">ไม่ระบุ</option>
              </select> 
            </div>
          </div>
          <br>


          <div class="row">
            <div class="col-lg-2">
          <label for="exampleFormControlInput1" class="form-text" >
            
            ชื่อเต็ม <span class="text-danger">*(คำนำหน้าชื่อ)</span>
          </label>
          <input
            type="text"
            class="form-control"
            id="exampleFormControlInput1"
            required
          />
        </div>
              <div class="col-lg-2">
          <label for="exampleFormControlInput1" class="form-text">
            ชื่อ <span class="text-danger">*</span>
          </label>
          <input
            type="text"
            class="form-control"
            id="exampleFormControlInput1"
            required
          />
        </div>
           <div class="col-lg-2">
          <label for="exampleFormControlInput1" class="form-text">
            นามสกุล <span class="text-danger">*</span>
          </label>
          <input
            type="text"
            class="form-control"
            id="exampleFormControlInput1"
            required
          />
        </div>
           <div class="col-lg-2">
          <label for="exampleFormControlInput1" class="form-text">
            บัตรประชาชน <span class="text-danger">*</span>
          </label>
          <input
            type="text"
            class="form-control"
            id="exampleFormControlInput1"
            required
          />
        </div>
           <div class="col-lg-2">
          <label for="exampleFormControlInput1" class="form-text">
            เบอร์โทรศัพท์ <span class="text-danger">*</span>
          </label>
          <input
            type="text"
            class="form-control"
            id="exampleFormControlInput1"
            required
          />
        </div>
          </div>
          <br>
         <div class="row">
               <div class="col-lg-4">
          <label for="exampleFormControlInput1" class="form-text">
            line (ถ้ามี)
          </label>
          <input
            type="text"
            class="form-control"
            id="exampleFormControlInput1"
            required
          />
        </div>
        <div class="col-lg-4">
          <label for="exampleFormControlInput1" class="form-text">
            Facebook (ถ้ามี)
          </label>
          <input
            type="text"
            class="form-control"
            id="exampleFormControlInput1"
            required
          />
        </div>
        <div class="col-lg-4">
          <label for="exampleFormControlInput1" class="form-text">
            อีเมล
          </label>
          <input
            type="text"
            class="form-control"
            id="exampleFormControlInput1"
            required
          />
        </div>
        
         </div>
         <br>
        <div class="row">
            <div class="col-lg-3">
              <label for="exampleFormControlInput1" class="form-text"> วุฒิการศึกษา </label>
                <span class="text-danger">*</span>
              <select
                class="form-select"
                aria-label="Default select example"
                id="exampleSelect"
              >
                <option selected>เลือก...</option>
                <option value="1">ปริญญาตรี</option>
                <option value="2">ปริญญาโท</option>
                <option value="3">ปริญญาเอก</option>
              </select>
            </div>
            <div class="col-lg-5">
          <label for="exampleFormControlInput1" class="form-text">
            ชื่อสถานศึกษาเดิม <span class="text-danger">*</span>
          </label>
          <input
            type="text"
            class="form-control"
            id="exampleFormControlInput1"
            required
          />
        </div>
         <div class="col-lg-3">
              <label for="exampleFormControlInput1" class="form-text"> จังหวัด </label>
                <span class="text-danger">*</span>
              <select
                class="form-select"
                aria-label="Default select example"
                id="exampleSelect"
              >
                <option selected>เลือก...</option>
                <option value="1">กรุงเทพมหานคร</option>
                <option value="2">เชียงใหม่</option>
                <option value="3">ภูเก็ต</option>
              </select>
            </div>
        </div>
        <br>
        <div class="row">
            <div class="col-lg-3">
          <label for="exampleFormControlInput1" class="form-text">
            สาขาวิชาที่เรียนจบ <span class="text-danger">*</span>
          </label>
          <input
            type="text"
            class="form-control"
            id="exampleFormControlInput1"
            required
          />
        </div>
        <div class="col-lg-3">
          <label for="exampleFormControlInput1" class="form-text">
            ผลเกรดเฉลี่ย (GPX) <span class="text-danger">*</span>
          </label>
          <input
            type="text"
            class="form-control"
            id="exampleFormControlInput1"
            required
          />
        </div>
        </div>

        <div class="row">
            <div class="col-lg-3">
              <label for="exampleFormControlInput1" class="form-text"> มีความต้องการเพื่อกูยืมการศึกษา </label>
                <span class="text-danger">*</span>
              <select
                class="form-select"
                aria-label="Default select example"
                id="exampleSelect"
              >
                <option selected>เลือก...</option>
                <option value="1">ต้องการ</option>
                <option value="2">ไม่ต้องการ</option>
              </select>
            </div>
        </div>
            <br>
        <div class="row">
            <div class="col-lg-3">
          <label for="formFile" class="form-label"
            >เอกสารแนบ</label> <span class="text-danger">*</span
          >
          <input class="form-control" type="file" id="formFile" required>
          
        </div>
        </div>

       <div class="text-center mt-4">
  <button type="submit" class="btn btn-success btn-lg px-4 me-2">ยืนยัน</button>
  <button type="reset" class="btn btn-danger btn-lg px-4">ยกเลิก</button>
</div>




        </div>
            </div>
          </div>
        </div>
      </form>
    </div>

    <script
      src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"
      integrity="sha384-FKyoEForCGlyvwx9Hj09JcYn3nv7wiPVlz7YYwJrWVcXK/BmnVDxM+D2scQbITxI"
      crossorigin="anonymous"
    ></script>
  </body>
</html>
