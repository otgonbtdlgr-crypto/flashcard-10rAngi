<!DOCTYPE html>
<html lang="mn">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Үг цээжлэх апп</title>

    <style>
      :root {
        --main: #6c5cff;
        --bg: #f4f6fb;
        --card: #ffffff;
      }
      
      body {
        margin: 0;
        font-family: "Segoe UI", sans-serif;
        background: linear-gradient(135deg, #eef2ff, #f8f9ff);
      }
      
      /* HEADER */
      header {
        background: linear-gradient(135deg, #6c5cff, #8f7bff);
        color: white;
        padding: 20px;
        font-size: 20px;
        font-weight: bold;
        display: flex;
        justify-content: space-between;
        align-items: center;
      }
      
      /* SEARCH */
      .search-box {
        padding: 15px;
      }
      #search {
        width: 100%;
        padding: 12px 15px;
        border-radius: 12px;
        border: none;
        font-size: 14px;
        box-shadow: 0 5px 15px rgba(0,0,0,0.08);
      }
      
      /* NAV */
      .nav {
        display: flex;
        margin: 10px;
        background: white;
        border-radius: 12px;
        overflow: hidden;
        box-shadow: 0 5px 15px rgba(0,0,0,0.05);
      }
      .nav button {
        flex: 1;
        padding: 12px;
        border: none;
        background: transparent;
        cursor: pointer;
        font-weight: bold;
      }
      .nav button.active {
        background: var(--main);
        color: white;
      }
      
      /* GRID */
      .container {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(150px,1fr));
        gap: 15px;
        padding: 15px;
      }
      
      /* CARD */
      .card {
        perspective: 1000px;
      }
      .card-inner {
        height: 150px;
        transition: 0.6s;
        transform-style: preserve-3d;
        position: relative;
      }
      .card:hover .card-inner {
        transform: rotateY(180deg);
      }
      
      .card-front, .card-back {
        position: absolute;
        width: 100%;
        height: 100%;
        border-radius: 16px;
        display: flex;
        justify-content: center;
        align-items: center;
        padding: 15px;
        backface-visibility: hidden;
        box-shadow: 0 10px 25px rgba(0,0,0,0.1);
      }
      
      .card-front {
        background: var(--card);
        font-weight: bold;
        font-size: 16px;
      }
      
      .card-back {
        background: linear-gradient(135deg,#6c5cff,#9d8bff);
        color: white;
        transform: rotateY(180deg);
        font-size: 13px;
        text-align: center;
      }
      
      /* DARK MODE */
      .dark {
        background: #121212;
      }
      .dark header {
        background: linear-gradient(135deg,#1f1f2f,#2a2a40);
      }
      .dark .nav {
        background: #1e1e2f;
      }
      .dark .card-front {
        background: #1e1e2f;
        color: white;
      }
      .dark #search {
        background: #1e1e2f;
        color: white;
      }
      
      /* EMPTY */
      .empty {
        text-align: center;
        opacity: 0.6;
      }
      </style>
    </style>
  </head>

  <body>
    <header>
      📚 Үг цээжлэх апп
      <button onclick="toggleDark()">🌙</button>
    </header>

    <div class="search-box">
      <input
        type="text"
        id="search"
        placeholder="🔍 Үг хайх..."
        oninput="render()"
      />
    </div>

    <div class="nav">
      <button onclick="setLevel(1)" class="active">I</button>
      <button onclick="setLevel(2)">II</button>
      <button onclick="setLevel(3)">III</button>
    </div>

    <div class="container" id="cards"></div>

    <script>
      const data = [
        // ===== III түвшин =====
        {
          level: 3,
          word: `Хэт ягаан туяа`,
          work: `"Гүйдэл" эсээ `,
          author: `Л.Түдэв`,
          desc: `Нарны гэрлийн нэг хэсэг бөгөөд нүдэнд харагддаггүй богино долгионы цацраг юм. Энэ туяаны нөлөөгөөр бидний арьс борлож, түлэгддэг. Мөн арьсанд химийн өөрчлөлт оруулдаг.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 3,
          word: `Хэт улаан туяа`,
          work: `"Гүйдэл" эсээ `,
          author: `Л.Түдэв`,
          desc: `Биднийг наранд түлдэг, нүдэнд үл үзэгдэх нарны туяа. Энэ туяаны нөлөөгөөр арьс борлоно, бас D витамин үүсгэдэг сайн талтай.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 3,
          word: `Рентген туяаны гүйдэл`,
          work: `"Гүйдэл" эсээ `,
          author: `Л.Түдэв`,
          desc: `Рентген аппаратын доторх тодорхой чиглэл бүхий электронуудын урсгалыг хэлнэ.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 3,
          word: `Радио долгионы гүйдэл`,
          work: `"Гүйдэл" эсээ `,
          author: `Л.Түдэв`,
          desc: `Радио долгион гэдэг нь бидний эргэн тойронд байнга байдаг, мэдээлэл дамжуулдаг цахилгаан соронзон долгион юм.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 3,
          word: `Нарны радиус`,
          work: `"Дулаарлын айдас" эсээ`,
          author: `Л.Түдэв`,
          desc: `Тойргийн дурын цэгийг төвтэй холбогч шулуун хэрчим.`,
          page: `ХУУДАС:43`,
        },
        {
          level: 3,
          word: `Агаар мандал`,
          work: `"Дулаарлын айдас" эсээ`,
          author: `Л.Түдэв`,
          desc: `Дэлхийн хийн бүрхүүл.`,
          page: `ХУУДАС:43`,
        },
        {
          level: 3,
          word: `Ойн бүс`,
          work: `"Дулаарлын айдас" эсээ`,
          author: `Л.Түдэв`,
          desc: `Уур амьсгал, хөрснөөс хамааран мод ургах нөхцөл бүрдсэн газар.`,
          page: `ХУУДАС:43`,
        },
        {
          level: 3,
          word: `Хойд туйл`,
          work: `"Дулаарлын айдас" эсээ`,
          author: `Л.Түдэв`,
          desc: `Дэлхийн тэнхлэгийн хойд үзүүр буюу хамгийн хойд цэг.`,
          page: `ХУУДАС:43`,
        },
        {
          level: 3,
          word: `Тив`,
          work: `"Дулаарлын айдас" эсээ`,
          author: `Л.Түдэв`,
          desc: `Бие даасан том эх газар.`,
          page: `ХУУДАС:43`,
        },
        {
          level: 3,
          word: `Нейрон`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `Мэдрэлийн системийн хамгийн жижиг мэдээлэл дамжуулах үүрэгтэй эс.`,
          page: `ХУУДАС:62-64`,
        },
        {
          level: 3,
          word: `Синапс`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `Мэдээлэл нэг эсээс нөгөөд дамждаг холбооны зангилаа.`,
          page: `ХУУДАС:62-64`,
        },
        {
          level: 3,
          word: `Неокортекс`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `Тархины бор давхаргын хамгийн гадна хэсэг.`,
          page: `ХУУДАС:62-64`,
        },
        {
          level: 3,
          word: `Квант компьютер`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `Асар их хэмжээний өгөгдлийг нэгэн зэрэг боловсруулах чадалтай компьютер.`,
          page: `ХУУДАС:62-64`,
        },
        {
          level: 3,
          word: `ДНК компьютер`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `ДНК ашиглан мэдээлэл боловсруулдаг технологи.`,
          page: `ХУУДАС:62-64`,
        },
        {
          level: 3,
          word: `Засгийн газар`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `Улс орныг удирдах гүйцэтгэх засаглалын байгууллага.`,
          page: `ХУУДАС:62-64`,
        },

        // ===== II түвшин (бүрэн үргэлжилнэ...) =====
        {
          level: 2,
          word: `Оршихуй`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Амьдрах, байх, оршин тогтнох.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Эл дол болох`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Үеэ өнгөрөөсөн, хоцрогдсон байдал.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Өөрт хураах`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Өөрийн эзэмшилд оруулах.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Мунхрал`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Мухар сүсэгт итгэх байдал.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Эрлийзжих`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Гарал үүсэл холилдох.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Дун`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Далайд амьдардаг амьтны хатуу бүрхүүл.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Оюун санаа`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Ухаарч ойлгох чадвар.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Биш бус`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Байхгүй, хоосон.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Хоршил`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Хамтрах, нийлэх.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Үндэстэн`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Нэг хэл соёлтой хүмүүсийн нэгдэл.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Орчлон ертөнц`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Газар дэлхий оршин буй юмсын хамт.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Буян ба нүгэл`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Бусдын болон өөрийн төлөө хийх сайн үйл ба муу үйл.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Шунах`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Аливааг авах гэж хэтэрхий дурлах хүсэх.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Тэнгис`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Гадаад далайгаас эх газраар юм уу усан доорх өндөрлөгөөр тусгаарлагдсан ус, цаг уурын горимоор ялгагддаг их ус .`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Зайлах `,
          work: ` Холдох, бултах аргагүй`,
          author: `Д.Батбаяр`,
          desc: `Нэг хэл соёлтой хүмүүсийн нэгдэл.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Уужуу тэнүүн`,
          work: `"Өс өвөрлөх" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Тайван дөлгөөн, амар төвшин`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Хэтэрдэггүй`,
          work: `"Өс өвөрлөх" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Байгаа хэмжээнээс илүү гардаггүй.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Төлөг`,
          work: `"Өс өвөрлөх" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Хоёр настай хонь.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Зэрлэг`,
          work: `"Өс өвөрлөх" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Хүнд дасаагүй, тэжээмэл биш хээрийн догшин.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Барьчихжээ `,
          work: `"Өс өвөрлөх" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Хазах, идэх.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Тэнэглэл`,
          work: `"Өс өвөрлөх" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Ухаан мэдрэл нь хөгжил муутай, мунхаг дорой.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Галзуурах`,
          work: `"Өс өвөрлөх" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Ухаан мэдрэлээ алдах, хянах чадваргүй болох.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Гай тарих`,
          work: `"Өс өвөрлөх" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Бусдад төвөг удах.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 2,
          word: `Шээзгий`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Хулс, бургас зэргээг үдэж хийдэг, аргал түүдэг жижигхэн араг.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Хондон`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Эртнээс нааш, бичгийн хэлэнд элбэг тохиолдоно..`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Эртний янагш`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Эртнээс нааш, бичгийн хэлэнд элбэг тохиолдоно..`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Ганга`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Уул толгодын завсар, гуу жалга, цас борооны усанд идэгдэн гарсан суваг.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Хужирлах`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Малынхаа хүч таргыг сайн авхуулахын тулд хужир идүүлэхээр явах.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Гадас`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Юмыг тогтооход хэрэглэх, нэг үзүүрийг шовхлон хийсэн мод, төмөр хэрэгсэл.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Бие тавирах`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Бие нь тайвширах, хэвийн болох.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Дайрлага`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Далдын ямар нэг зүйлийн нөлөө.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Хот айлынхан`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Мал аж ахуй эрхэлж ойролцоо буусан хэд хэдэн өрх гэр.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Амнаас ам дамжих`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Нэг хүнээс нөгөөд дам ярих.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Саахалт`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Ойр зэргэлдээ буусан айл.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Балмагдах`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Гэнэтийн явдлаас айж цочих, тэвдэх.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Замхрах`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Сарниж үгүй болох, бодогдохоо болих.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Мухар сүсэг`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Буруу итгэл үнэмшил, дагаж мөрдөх шаардлагагүй бодол.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Хэрэгдэх`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Олон янзын торонд боож баглагдсан.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Лугших`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Нэгэн хэмээр цохилон хөдлөх.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Тошлой`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Нэг төрлийн жимс.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Араг савар `,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Бургасаар хийсэн аргал түүх хэрэгсэл, Савар – аргал хомоол зэргийг бөөгнүүлж түүхэд хэрэглэдэг, олон хуруу салаатай хамах хэрэгсэл.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Богц`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Арьс ширээр хийсэн эмээл дээгүүр хоёр тийш тэнцүү тэгнэх сав.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Бэл`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Уулын хажуугийн шувтрах налуу газар.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Толгой дохих`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Зөвшөөрөх.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Бишүүрхэх`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Халшрах халгах, улмаар зайгаа барих.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Саа тусах`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Мэдрэлийн эрхтний бүтцэд өөрчлөлт оруулдаг өвчин тусах.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Зохирол`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Аливаа зүйл нийцэх, эе эв таарах.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Жалга`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв `,
          desc: `Цас борооны ус урсаж тогтсон хонхор газар.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 2,
          word: `Дэнлүү`,
          work: `"Дулаарлын айдас" эсээ`,
          author: `Л.Түдэв`,
          desc: `Харанхуйг гэрэлтүүлдэг бүрхүүлтэй зул.`,
          page: `ХУУДАС:62-64`,
        },
        {
          level: 2,
          word: `Абугай`,
          work: `Авгайлан хүндэтгэж дуудах.`,
          author: `Л.Түдэв`,
          desc: `Бидний амьдарч буй ертөнц.`,
          page: `ХУУДАС:43`,
        },
        {
          level: 2,
          word: `Нам дор газрууд`,
          work: `"Дулаарлын айдас" эсээ`,
          author: `Л.Түдэв`,
          desc: `Далайн түвшнээс дээш ойролцоогоор 200 метр хүртэлх өндөрт орших тэгш гадаргуу.`,
          page: `ХУУДАС:43`,
        },
        {
          level: 2,
          word: `Сахарын цөл`,
          work: `"Дулаарлын айдас" эсээ`,
          author: `Л.Түдэв`,
          desc: `Ургамал бүрэн ургах нөхцөлгүй, байнгын хуурай уур амьсгалтай байгалийн бүс нутаг, Сахар бол дэлхийн хамгийн том халуун цөл бөгөөд хойд Африкт байдаг..`,
          page: `ХУУДАС:43`,
        },
        {
          level: 2,
          word: `Түгшүүр`,
          work: `"Дулаарлын айдас" эсээ`,
          author: `Л.Түдэв`,
          desc: `Аюул, осол тулгарсныг мэдэгдэх дохио.`,
          page: `ХУУДАС:43`,
        },
        {
          level: 2,
          word: `Мөчлөг`,
          work: `"Дулаарлын айдас" эсээ`,
          author: `Л.Түдэв`,
          desc: `Онцлог шинжээрээ бусдаас ялгарах, цаг хугацааны хэсэг тодорхой хугацаанд давтагдах хэмнэл.`,
          page: `ХУУДАС:43`,
        },
        {
          level: 2,
          word: `Хэм`,
          work: `"Дулаарлын айдас" эсээ`,
          author: `Л.Түдэв`,
          desc: `Цаг хугацааны хэмжээ.`,
          page: `ХУУДАС:43`,
        },
        {
          level: 2,
          word: `Цайз`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `Хил хязгаарыг сахих хамгаалах зорилгоор байгуулсан хэрэм, бэхлэлт.`,
          page: `ХУУДАС:62-64`,
        },
        {
          level: 2,
          word: `Сохор номин`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `Үнэрлэх чадвар маш сайн, зурамтай төстэй нэгэн зүйл амьтан.`,
          page: `ХУУДАС:62-64`,
        },
        {
          level: 2,
          word: `Очир эрдэнийн жинс`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `Монголын түүхэн дэх төрийн дээд түшмэд, тайж нарын малгайн оройд залдаг байсан чимэг, Жинс нь тухайн хүний хэргэм зэрэг зиндааг илтгэдэг байсан.`,
          page: `ХУУДАС:62-64`,
        },
        {
          level: 2,
          word: `Тэрбум`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `1000000000=109 тэнцэх тоо.`,
          page: `ХУУДАС:62-64`,
        },
        {
          level: 2,
          word: `Махбод`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `Амьд зүйлийн бие цогц.`,
          page: `ХУУДАС:62-64`,
        },
        {
          level: 2,
          word: `Уураг тархи`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `Хүний бие махбодын бүхий л үйл ажиллагааг зохицуулагч, чухал эрхтэн Их тархи, бага тархи, тархины багана гэсэн бүтэцтэй.`,
          page: `ХУУДАС:62-64`,
        },
        {
          level: 2,
          word: `Хэвших`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `Хэв загвартай болж тогтсон.`,
          page: `ХУУДАС:62-64`,
        },
        {
          level: 2,
          word: `Дархлагдах`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `Тусгай хамгаалалт бүхий газар.`,
          page: `ХУУДАС:62-64`,
        },
        {
          level: 2,
          word: `Гавал`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `Хүн, нугалмайтан амьтны толгойн ясны уураг тархи агуулсан хэсэг.`,
          page: `ХУУДАС:62-64`,
        },
        {
          level: 2,
          word: `Эрт балрын цаг`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `Хүн төрөлхтөн дөнгөж үүсэж бий болж байсан цаг хугацаа.`,
          page: `ХУУДАС:62-64`,
        },
        {
          level: 2,
          word: `Журам`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `Дагаж мөрдөх хэм хэмжээ.`,
          page: `ХУУДАС:62-64`,
        },
        {
          level: 2,
          word: `Зөнөх`,
          work: `"Хувь хүний засгийн газар" эсээ`,
          author: `Л.Түдэв`,
          desc: `Хүн амьтны анс хөгширч ухаан мэдрэл муудах.`,
          page: `ХУУДАС:62-64`,
        },

        // ===== I түвшин =====
        {
          level: 1,
          word: `Анир`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Бараг мэдэгдэхгүй сул чимээ.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 1,
          word: `Хуримтлал`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Нэг дор цугларсан зүйл.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 1,
          word: `Харь`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Гадаад, өөр улсын зүйл.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 1,
          word: `Эрэг`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Усны зах, ирмэг газар.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 1,
          word: `Далай`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Том усан сан.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 1,
          word: `Шуугиан`,
          work: `"Үг" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Олон дуу чимээний нийлбэр.`,
          page: `ХУУДАС:40`,
        },
        {
          level: 1,
          word: `Талбай`,
          work: `"Өс өвөрлөх" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Орон зай, хэмжигдэхүүн.`,
          page: `ХУУДАС:36`,
        },
        {
          level: 1,
          word: `Хор`,
          work: `"Өс өвөрлөх" бичил эх`,
          author: `Д.Батбаяр`,
          desc: `Хордуулах бодис.`,
          page: `ХУУДАС:36`,
        },
        {
          level: 1,
          word: `Хорвоо дэлхий`,
          work: `"Дулаарлын айдас" эсээ`,
          author: `Л.Түдэв`,
          desc: `Бидний амьдарч буй ертөнц.`,
          page: `ХУУДАС:43`,
        },
        {
          level: 1,
          word: `Хээр`,
          work: `"Гүйдэл" эсээ`,
          author: `Л.Түдэв`,
          desc: `Алс, хүнгүй газар.`,
          page: `ХУУДАС:47-49`,
        },
        {
          level: 1,
          word: `Дэлхий`,
          work: `"Дулаарлын айдас" эсээ`,
          author: `Л.Түдэв`,
          desc: `Нарыг тойрдог гараг.`,
          page: `ХУУДАС:43`,
        },
        {
          level: 1,
          word: `Мөс`,
          work: `"Дулаарлын айдас" эсээ`,
          author: `Л.Түдэв`,
          desc: `Хөлдсөн ус.`,
          page: `ХУУДАС:43`,
        },
      ];

      let currentLevel = 1;

      function setLevel(l) {
        currentLevel = l;
        document
          .querySelectorAll(".nav button")
          .forEach((b, i) => b.classList.toggle("active", i === l - 1));
        render();
      }
      function render() {
        const c = document.getElementById("cards");
        const keyword = document
          .getElementById("search")
          .value.toLowerCase()
          .trim();

        let filtered = data.filter((d) => d.level === currentLevel);

        if (keyword) {
          filtered = filtered.filter(
            (d) =>
              d.word.toLowerCase().includes(keyword) ||
              d.desc.toLowerCase().includes(keyword) ||
              d.author.toLowerCase().includes(keyword) ||
              d.work.toLowerCase().includes(keyword)
          );
        }

        c.innerHTML = "";

        if (filtered.length === 0) {
          c.innerHTML = "<div class='empty'>😢 Олдсонгүй</div>";
          return;
        }

        filtered.forEach((i) => {
          c.innerHTML += `
      <div class="card">
        <div class="card-inner">
        
          <div class="card-front">
            ${i.word}
          </div>

          <div class="card-back">
            <div>
              <h3>${i.word}</h3>
              <p>${i.desc}</p>
              <small>📖 ${i.work}</small><br>
              <small>✍️ ${i.author}</small><br>
              <small>📄 ${i.page}</small>
            </div>
          </div>

        </div>
      </div>
    `;
        });
      }
    </script>
  </body>
</html>
