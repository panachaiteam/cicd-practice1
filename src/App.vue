
<template>
  <main class="page">
    <nav class="navbar">
      <h2>NAN<span> TRAVEL</span></h2>
      <div>
        <a href="#home">หน้าแรก</a>
        <a href="#places">สถานที่ท่องเที่ยว</a>
        <a href="#gallery">แกลเลอรี</a>
      </div>
    </nav>

    <header id="home" class="hero">
      <div class="hero-content">
        <span>WELCOME TO NAN THAILAND</span>
        <h1>น่าน...เมืองแห่งความสุข</h1>
        <p>สัมผัสธรรมชาติ วัฒนธรรม และวิถีชีวิตที่เรียบง่าย</p>
        <a href="#places" class="btn">ค้นพบเมืองน่าน</a>
      </div>
    </header>

    <section id="places" class="section">
      <div class="heading">
        <span>DISCOVER NAN</span>
        <h2>สถานที่ท่องเที่ยวแนะนำ</h2>
        <p>เดินทางไปสัมผัสความสวยงามของจังหวัดน่าน</p>
      </div>

      <div class="cards">
        <article class="card">
          <img
            src="https://images.unsplash.com/photo-1605640840605-14ac1855827b?w=900"
            alt="วัดภูมินทร์"
          >
          <div class="card-body">
            <small>CULTURE & HISTORY</small>
            <h3>วัดภูมินทร์</h3>
            <p>ชมความงดงามของสถาปัตยกรรมล้านนา และภาพจิตรกรรมฝาผนังปู่ม่านย่าม่านอันเลื่องชื่อ</p>
            <a href="https://www.tourismthailand.org/Destinations/Provinces/Nan/108" target="_blank">ดูข้อมูลเพิ่มเติม ↗</a>
          </div>
        </article>

        <article class="card">
          <img
            src="https://www.drivecarrental.com/th/media/sites/2/2025/04/travel-between-seasons-05.jpg"
            alt="ดอยเสมอดาว"
          >
          <div class="card-body">
            <small>NATURE & CAMPING</small>
            <h3>ดอยเสมอดาว</h3>
            <p>ชมทะเลหมอก พระอาทิตย์ขึ้น และท้องฟ้าที่เต็มไปด้วยดวงดาวท่ามกลางธรรมชาติ</p>
            <a href="https://www.tourismthailand.org/Destinations/Provinces/Nan/108" target="_blank">ดูข้อมูลเพิ่มเติม ↗</a>
          </div>
        </article>

        <article class="card">
          <img
            src="https://assets.bucketlistly.blog/sites/5adf778b6eabcc00190b75b1/content_entry5b155bed5711a8176e9f9783/6014b7562d0baf000b1a288e/files/thailand-nan-travel-photo-20210129083259504-main-image.jpg"
            alt="บ่อเกลือ"
          >
          <div class="card-body">
            <small>LOCAL LIFESTYLE</small>
            <h3>บ่อเกลือ</h3>
            <p>เรียนรู้วิถีชีวิตชุมชนและภูมิปัญญาการทำเกลือสินเธาว์จากบ่อเกลือธรรมชาติ</p>
            <a href="https://www.tourismthailand.org/Trip-Planner/Suggestion-Detail/nan-3-days" target="_blank">ดูข้อมูลเพิ่มเติม ↗</a>
          </div>
        </article>
      </div>
    </section>

    <section id="gallery" class="gallery">
      <div class="heading">
        <span>NAN PHOTO GALLERY</span>
        <h2>ภาพความประทับใจจากเมืองน่าน</h2>
        <p>เสน่ห์ที่รอให้คุณออกไปสัมผัส</p>
      </div>

      <div class="gallery-grid">
        <div class="photo photo-large">
          <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/dc/Sunset_Duo_tree_Doi_Samer_Dao_Sri_Nan_National_Park.jpg/960px-Sunset_Duo_tree_Doi_Samer_Dao_Sri_Nan_National_Park.jpg" alt="ดอยเสมอดาว">
          <span>ดอยเสมอดาว</span>
        </div>

        <div class="photo">
          <img src="https://www.autoinfo.co.th/uploads/2025/08/640_2025081923532935.jpg" alt="บ่อเกลือ">
          <span>วิถีชีวิตบ่อเกลือ</span>
        </div>

        <div class="photo">
          <img src="https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?w=800" alt="ธรรมชาติ">
          <span>ธรรมชาติและขุนเขา</span>
        </div>
        
        <div class="photo">
          <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=800" alt="วิวภูเขา">
          <span>บรรยากาศเมืองเหนือ</span>
        </div>
      </div>
    </section>

    <footer>
      <h2>NAN TRAVEL</h2>
      <p>เปิดประสบการณ์การเดินทาง สัมผัสเสน่ห์เมืองน่าน</p>
      <p>จัดทำโดย ปณชัย พ่วงขำ</p>
      <small>© 2026 NAN TRAVEL</small>
    </footer>
  </main>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;500;600;700;800&display=swap');

* {
  box-sizing: border-box;
  scroll-behavior: smooth;
}

.page {
  font-family: 'Prompt', sans-serif;
  color: #293d32;
  background: #faf9f5;
}

.navbar {
  height: 75px;
  padding: 0 8%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: white;
}

.navbar h2 {
  font-size: 23px;
  color: #294b39;
}

.navbar h2 span {
  color: #bd965e;
}

.navbar div {
  display: flex;
  gap: 28px;
}

.navbar a {
  text-decoration: none;
  color: #354b3d;
  font-size: 14px;
}

.navbar a:hover {
  color: #bd965e;
}

.hero {
  min-height: 570px;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  color: white;
  padding: 40px 20px;
  background:
    linear-gradient(rgba(13, 35, 24, .48), rgba(13, 35, 24, .65)),
    url('https://upload.wikimedia.org/wikipedia/commons/thumb/d/dc/Sunset_Duo_tree_Doi_Samer_Dao_Sri_Nan_National_Park.jpg/960px-Sunset_Duo_tree_Doi_Samer_Dao_Sri_Nan_National_Park.jpg')
    center/cover;
}

.hero-content span {
  letter-spacing: 5px;
  color: #e7c38f;
  font-size: 13px;
}

.hero h1 {
  font-size: clamp(34px, 5vw, 58px);
  margin: 20px 0;
}

.hero p {
  color: #eee;
  margin-bottom: 35px;
}

.btn {
  display: inline-block;
  padding: 13px 30px;
  border-radius: 30px;
  background: #bd965e;
  color: white;
  text-decoration: none;
  transition: .3s;
}

.btn:hover {
  background: #947043;
  transform: translateY(-3px);
}

.section {
  padding: 85px 8%;
}

.heading {
  text-align: center;
  margin-bottom: 45px;
}

.heading span {
  color: #bd965e;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 4px;
}

.heading h2 {
  font-size: 30px;
  margin: 12px 0;
}

.heading p {
  color: #888;
  font-size: 14px;
}

.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 28px;
}

.card {
  overflow: hidden;
  border-radius: 16px;
  background: white;
  box-shadow: 0 8px 25px rgba(0,0,0,.06);
  transition: .3s;
}

.card:hover {
  transform: translateY(-9px);
  box-shadow: 0 15px 35px rgba(0,0,0,.13);
}

.card img {
  display: block;
  width: 100%;
  height: 245px;
  object-fit: cover;
  transition: .5s;
}

.card:hover img {
  transform: scale(1.06);
}

.card-body {
  padding: 25px;
}

.card-body small {
  color: #bd965e;
  letter-spacing: 2px;
  font-size: 10px;
}

.card-body h3 {
  color: #294b39;
  font-size: 23px;
  margin: 12px 0;
}

.card-body p {
  color: #777;
  font-size: 14px;
  line-height: 1.9;
  min-height: 80px;
}

.card-body a {
  display: inline-block;
  margin-top: 12px;
  color: #947043;
  font-size: 13px;
  text-decoration: none;
}

.card-body a:hover {
  color: #294b39;
}

.gallery {
  padding: 80px 8%;
  background: #f0eee6;
}

.gallery-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  grid-template-rows: 220px 220px;
  gap: 15px;
}

.photo {
  position: relative;
  overflow: hidden;
  border-radius: 13px;
}

.photo-large {
  grid-row: span 2;
}

.photo img {
  width: 100%;
  height: 100%;
  display: block;
  object-fit: cover;
  transition: .5s;
}

.photo:hover img {
  transform: scale(1.1);
}

.photo span {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  padding: 30px 18px 16px;
  color: white;
  font-size: 16px;
  background: linear-gradient(transparent, rgba(0,0,0,.7));
}

footer {
  padding: 45px 20px;
  text-align: center;
  background: #294b39;
  color: white;
}

footer h2 {
  letter-spacing: 4px;
}

footer p {
  font-size: 13px;
  color: #ddd;
}

footer small {
  display: block;
  margin-top: 20px;
  color: #aebdb2;
}

@media (max-width: 768px) {
  .navbar {
    padding: 0 5%;
  }

  .navbar div {
    gap: 12px;
  }

  .navbar a {
    font-size: 11px;
  }

  .navbar h2 {
    font-size: 17px;
  }

  .hero {
    min-height: 430px;
  }

  .section,
  .gallery {
    padding: 55px 6%;
  }

  .cards {
    grid-template-columns: 1fr;
  }

  .gallery-grid {
    grid-template-columns: 1fr 1fr;
    grid-template-rows: 200px 160px 160px;
  }

  .photo-large {
    grid-column: span 2;
    grid-row: span 1;
  }
}
</style>
