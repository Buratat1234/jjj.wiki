<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>ศูนย์พัฒนาการเรียนรู้เพื่อชุมชนที่ยั่งยืน</title>

  <!-- Google Font: Kanit -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;600;700&display=swap" rel="stylesheet">

  <!-- Tailwind (CDN) -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Lucide Icons (CDN) -->
  <script src="https://unpkg.com/lucide@latest"></script>
  <!-- Chart.js CDN -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>


  <style>
    body { font-family: 'Kanit', system-ui, -apple-system, Segoe UI, Roboto, sans-serif; }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    /* Custom active state for sidebar buttons */
    .sidebar-active {
        background-color: rgba(255, 255, 255, 0.2); /* Slightly brighter white for active */
        box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    }
    .table-fixed { table-layout: fixed; }
  </style>
</head>
<body class="antialiased min-h-screen bg-white">

  <!-- ===== Root (Landing / Entrepreneur / Customer) ===== -->
  <div id="root">

    <!-- ===== Landing ===== -->
    <section id="view-landing" class="flex flex-col items-center justify-center min-h-screen p-6 text-center">
      <div class="max-w-3xl">
        <h1 class="text-4xl md:text-6xl font-bold text-gray-800 mb-4">
          ยินดีต้อนรับสู่ “ศูนย์พัฒนาการเรียนรู้เพื่อชุมชนที่ยั่งยืน”
        </h1>
        <p class="text-lg md:text-xl text-gray-600 mb-8">
          เชื่อมต่อโอกาสสนับสนุนชุมชนท่าเรือและลูกค้าในที่เดียว
        </p>
        <p class="text-md text-gray-500 mb-10">กรุณาเลือกประเภทการเข้าใช้งานของคุณ:</p>
        <div class="flex flex-col md:flex-row gap-4 justify-center">
          <!-- FIX: Corrected viewId passed to navigate() -->
          <button onclick="navigate('view-entrepreneur')"
                  class="bg-[#0A2342] text-white font-semibold py-3 px-8 rounded-lg shadow-lg hover:bg-opacity-90 transition duration-300 transform hover:scale-105">
            สำหรับผู้เรียน
          </button>
          <button onclick="navigate('view-customer')"
                  class="bg-[#3EB489] text-white font-semibold py-3 px-8 rounded-lg shadow-lg hover:bg-opacity-90 transition duration-300 transform hover:scale-105">
            สำหรับลูกค้า
          </button>
        </div>
      </div>
    </section>

    <!-- ===== Entrepreneur ===== -->
    <section id="view-entrepreneur" class="hidden">
      <div class="flex h-screen">
        <!-- Sidebar -->
        <aside class="w-64 text-white flex-col no-scrollbar overflow-y-auto hidden md:flex bg-[#0A2342]">
          <div class="p-6 text-center border-b border-gray-700">
            <h2 class="text-2xl font-bold text-[#FFD700]">ENTREPRENEUR</h2>
          </div>
          <nav class="flex-1 p-4 space-y-2">
            <button class="w-full text-left flex items-center px-4 py-3 rounded-lg hover:bg-white/10"
                    data-tab-group="ent" data-target="ent-dashboard">
              <i data-lucide="layout-dashboard" class="mr-3"></i> Dashboard
            </button>
            <button class="w-full text-left flex items-center px-4 py-3 rounded-lg hover:bg-white/10"
                    data-tab-group="ent" data-target="ent-courses">
              <i data-lucide="book-open-check" class="mr-3"></i> คอร์สเรียน
            </button>
            <button class="w-full text-left flex items-center px-4 py-3 rounded-lg hover:bg-white/10"
                    data-tab-group="ent" data-target="ent-mentors">
              <i data-lucide="calendar-days" class="mr-3"></i> ที่ปรึกษา
            </button>
            <button class="w-full text-left flex items-center px-4 py-3 rounded-lg hover:bg-white/10"
                    data-tab-group="ent" data-target="ent-network">
              <i data-lucide="users" class="mr-3"></i> เครือข่ายการสอน
            </button>
            <button class="w-full text-left flex items-center px-4 py-3 rounded-lg hover:bg-white/10"
                    data-tab-group="ent" data-target="ent-profile">
              <i data-lucide="package" class="mr-3"></i> โปรไฟล์
            </button>
          </nav>
          <div class="p-4 border-t border-gray-700">
            <!-- FIX: Corrected viewId passed to navigate() -->
            <button onclick="navigate('view-landing')"
                    class="w-full flex items-center justify-center px-4 py-3 rounded-lg text-white bg-red-500 hover:bg-red-600 transition">
              <i data-lucide="log-out" class="mr-3"></i> ออกจากระบบ
            </button>
          </div>
        </aside>

        <!-- Right Content Area -->
        <div class="flex-1 flex flex-col bg-gray-50">
          <!-- Topbar -->
          <header class="flex items-center justify-between p-4 bg-white border-b">
            <!-- Header title will be dynamically updated by JS -->
            <h1 id="ent-header-title" class="text-2xl font-semibold text-gray-800">Dashboard</h1>
            <div class="flex items-center space-x-4">
              <i data-lucide="bell" class="text-gray-500"></i>
              <img src="https://placehold.co/40x40/0A2342/FFD700?text=E" alt="E"
                   class="w-10 h-10 rounded-full cursor-pointer border-2 border-[#0A2342]" />
            </div>
          </header>

          <!-- Content -->
          <main class="flex-1 p-6 md:p-8 overflow-y-auto">
            <!-- ===== Dashboard ===== -->
            <div id="ent-dashboard" data-tab-content="ent" class="space-y-6">
              <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <!-- คอร์สล่าสุด -->
                <div class="bg-white p-6 rounded-xl shadow-md flex flex-col">
                  <h3 class="text-xl font-bold text-[#0A2342] mb-2">คอร์สเรียนล่าสุดของฉัน</h3>
                  <p class="text-gray-600 mb-4">ดูคอร์สที่กำลังเรียน พร้อมคลิกไปคลิปการสอนได้ทันที</p>
                  <button class="w-full bg-[#0A2342] text-white font-semibold py-2 px-4 rounded-lg hover:bg-opacity-90 transition" onclick="openModal('modal-latest')">ดูรายละเอียด</button>
                </div>

                <!-- ปฏิทินการเรียน (ตารางสัปดาห์) -->
                <div class="bg-white p-6 rounded-xl shadow-md">
                  <h3 class="text-xl font-bold text-[#0A2342] mb-2">ปฏิทินการเรียน (สัปดาห์นี้)</h3>
                  <p class="text-sm text-gray-600 mb-3" id="calendar-week-label">สัปดาห์</p>
                  <div class="overflow-x-auto">
                    <table class="w-full table-fixed border text-sm">
                      <thead>
                        <tr class="bg-gray-100">
                          <th class="w-20 p-2 border">เวลา</th>
                          <th class="p-2 border" id="d1"></th>
                          <th class="p-2 border" id="d2"></th>
                          <th class="p-2 border" id="d3"></th>
                          <th class="p-2 border" id="d4"></th>
                          <th class="p-2 border" id="d5"></th>
                          <th class="p-2 border" id="d6"></th>
                          <th class="p-2 border" id="d7"></th>
                        </tr>
                      </thead>
                      <tbody id="week-grid">
                        <!-- แถวเวลาจะเติมด้วย JS -->
                      </tbody>
                    </table>
                  </div>
                  <p class="text-xs text-gray-500 mt-2">คลิกช่องว่างเพื่อเพิ่มแผนเรียน หรือคลิกกิจกรรมเพื่อแก้ไข</p>
                </div>

                <!-- ประกาศจากที่ปรึกษา -->
                <div class="bg-white p-6 rounded-xl shadow-md flex flex-col">
                  <h3 class="text-xl font-bold text-[#0A2342] mb-2">ประกาศจากที่ปรึกษา</h3>
                  <ul class="text-gray-700 space-y-2 mb-4">
                    <li>• ปรับการบ้านบทที่ 2 ส่งภายใน ศุกร์นี้</li>
                    <li>• มีห้องถามตอบสด วันพฤหัส 19:30</li>
                  </ul>
                  <button class="w-full bg-[#0A2342] text-white font-semibold py-2 px-4 rounded-lg hover:bg-opacity-90 transition"
                          onclick="openChatWith('mentor')">
                    เปิดแชท (Mentor)
                  </button>
                  <button class="w-full mt-2 border-2 border-[#0A2342] text-[#0A2342] font-semibold py-2 px-4 rounded-lg hover:bg-[#0A2342] hover:text-white transition"
                          onclick="openChatWith('teacher')">
                    เปิดแชท (ครูผู้สอน)
                  </button>
                </div>
              </div>
            </div>

            <!-- ===== Courses ===== -->
            <div id="ent-courses" data-tab-content="ent" class="hidden space-y-6">
                <h2 class="text-2xl font-semibold text-gray-800 mb-4">คอร์สเรียน</h2>
                <div class="flex flex-wrap gap-2" id="pillars"></div>
                <div class="grid lg:grid-cols-2 gap-6" id="course-area"></div>
            </div>

            <!-- ===== Mentors (Chat) ===== -->
            <div id="ent-mentors" data-tab-content="ent" class="hidden grid lg:grid-cols-3 gap-6">
              <div class="lg:col-span-2 bg-white rounded-xl shadow border flex flex-col">
                <div class="p-4 border-b flex items-center gap-2">
                  <i data-lucide="message-square-more"></i>
                  <b>ห้องแชทให้คำปรึกษา</b>
                  <span class="ml-auto text-sm text-gray-600">คุยกับ:
                    <select id="chat-target" class="border rounded px-2 py-1 text-sm ml-2">
                      <option value="mentor">Mentor</option>
                      <option value="teacher">ครูผู้สอน</option>
                    </select>
                  </span>
                </div>
                <div id="mentor-msgs" class="flex-1 p-4 space-y-3 overflow-y-auto h-80"></div>
                <div class="p-3 border-t flex gap-2">
                  <input id="mentor-input" placeholder="พิมพ์ข้อความ..." class="flex-1 border rounded-lg px-3 py-2 focus:outline-none" />
                  <button onclick="sendMentor()" class="px-4 py-2 rounded-lg bg-[#0A2342] text-white flex items-center gap-2">
                    <i data-lucide="send" class="w-4 h-4"></i> ส่ง
                  </button>
                </div>
              </div>
              <div class="bg-white rounded-xl shadow p-4 border">
                <h4 class="font-semibold mb-2">จองเวลาปรึกษา</h4>
                <p class="text-sm text-gray-600 mb-3">เลือกช่วงเวลาที่สะดวก</p>
                <div class="border rounded-lg p-3">
                  <div class="flex items-center justify-between mb-2">
                    <b>สิงหาคม 2025</b>
                    <i data-lucide="calendar-check"></i>
                  </div>
                  <div class="grid grid-cols-2 gap-2">
                    <button class="border rounded-lg py-2 hover:bg-gray-50">พฤ 14:00</button>
                    <button class="border rounded-lg py-2 hover:bg-gray-50">ศ 10:00</button>
                    <button class="border rounded-lg py-2 hover:bg-gray-50">ส 09:30</button>
                    <button class="border rounded-lg py-2 hover:bg-gray-50">อา 15:00</button>
                  </div>
                </div>
                <button class="mt-4 w-full px-4 py-2 rounded-lg bg-[#0A2342] text-white">ยืนยันการจอง</button>
              </div>
            </div>

            <!-- ===== Network (Teaching Network) ===== -->
            <div id="ent-network" data-tab-content="ent" class="hidden space-y-6">
                <h2 class="text-2xl font-semibold text-gray-800 mb-4">เครือข่ายการสอน</h2>
                <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
                    <div class="bg-white rounded-xl shadow p-4 border">
                        <img src="https://placehold.co/600x180/0A2342/FFFFFF?text=สภาเด็กและเยาวชน+เทศบาล+ต.+ท่าเรือ" class="w-full h-32 object-contain rounded" alt="สภาเด็กและเยาวชน เทศบาลตำบลท่าเรือ">
                        <h4 class="font-semibold mt-3">สภาเด็กและเยาวชน เทศบาลตำบลท่าเรือ</h4>
                        <p class="text-sm text-gray-600 mt-1">เวทีพัฒนา “ผู้นำเยาวชน” ผ่านโครงการจิตอาสา ทักษะอาชีพ และการมีส่วนร่วมวางแผนกิจกรรมเรียนรู้ในชุมชน</p>
                        <a href="mailto:youth@example.com" class="inline-flex items-center gap-2 mt-2 text-[#0A2342]"><i data-lucide="mail" class="w-4 h-4"></i> ติดต่อ</a>
                    </div>
                    <div class="bg-white rounded-xl shadow p-4 border">
                        <img src="https://placehold.co/600x180/3EB489/FFFFFF?text=พม.+อำเภอเมืองท่าเรือ" class="w-full h-32 object-contain rounded" alt="สำนักงานพัฒนาสังคม อำเภอเมืองท่าเรือ">
                        <h4 class="font-semibold mt-3">สำนักงานพัฒนาสังคม อำเภอเมืองท่าเรือ</h4>
                        <p class="text-sm text-gray-600 mt-1">สนับสนุนสวัสดิการสังคม/ครอบครัว เป้าหมายคือการยกระดับความเข้มแข็งชุมชนผ่านหลักสูตรทักษะชีวิตและการคุ้มครองทางสังคม</p>
                        <a href="mailto:msdhs@example.com" class="inline-flex items-center gap-2 mt-2 text-[#0A2342]"><i data-lucide="mail" class="w-4 h-4"></i> ติดต่อ</a>
                    </div>
                    <div class="bg-white rounded-xl shadow p-4 border">
                        <img src="https://placehold.co/600x180/FFD700/0A2342?text=มหาวิทยาลัยราชภัฏพระนครศรีอยุธยา" class="w-full h-32 object-contain rounded" alt="มหาวิทยาลัยราชภัฏพระนครศรีอยุธยา">
                        <h4 class="font-semibold mt-3">มหาวิทยาลัยราชภัฏพระนครศรีอยุธยา</h4>
                        <p class="text-sm text-gray-600 mt-1">พันธมิตรด้านองค์ความรู้ มายกระดับ “หลักสูตรชุมชน” สู่การเรียนรู้ตลอดชีวิต พร้อมคลินิกวิชาการ/วิจัยเพื่อชุมชน</p>
                        <a href="mailto:uni@example.com" class="inline-flex items-center gap-2 mt-2 text-[#0A2342]"><i data-lucide="mail" class="w-4 h-4"></i> ติดต่อ</a>
                    </div>
                </div>

                <div class="bg-white rounded-xl shadow p-4 border">
                    <h4 class="font-semibold mb-2">กระดานประกาศและสนทนาระหว่างเครือข่ายการสอน</h4>
                    <div class="p-3 border rounded-lg mt-3">
                        <div id="org-chat" class="h-48 overflow-y-auto space-y-2">
                            <div class="max-w-[80%] p-2 rounded bg-gray-100">ยินดีต้อนรับสู่เครือข่ายการสอน</div>
                        </div>
                        <div class="flex gap-2 mt-2">
                            <input id="org-input" placeholder="พิมพ์ข้อความ…" class="flex-1 border rounded-lg px-3 py-2">
                            <button onclick="sendOrg()" class="px-3 py-2 rounded-lg bg-[#0A2342] text-white">ส่ง</button>
                        </div>
                    </div>
                </div>
            </div>

            <!-- ===== Profile ===== -->
            <div id="ent-profile" data-tab-content="ent" class="hidden grid lg:grid-cols-3 gap-6">
              <div class="lg:col-span-2 bg-white rounded-xl shadow p-4 border">
                <h4 class="font-semibold">คอร์สที่ลงเรียน</h4>
                <div class="mt-3 space-y-3">
                  <div class="p-3 border rounded-lg flex items-center justify-between">
                    <div>
                      <p class="text-sm text-gray-500">ทักษะธุรกิจ</p>
                      <p class="font-semibold">การสร้างธุรกิจเบื้องต้น</p>
                      <div class="w-full h-2 bg-gray-200 rounded mt-2"><div class="h-2 bg-[#0A2342] rounded" style="width:75%"></div></div>
                    </div>
                    <button class="px-3 py-1 rounded-lg border flex items-center gap-1" onclick="downloadCertificate('การสร้างธุรกิจเบื้องต้น')">
                      <i data-lucide="download" class="w-4 h-4"></i> รับเกียรติบัตร
                    </button>
                  </div>
                  <div class="p-3 border rounded-lg flex items-center justify-between">
                    <div>
                      <p class="text-sm text-gray-500">สิ่งแวดล้อม</p>
                      <p class="font-semibold">SDGs และความยั่งยืน</p>
                      <div class="w-full h-2 bg-gray-200 rounded mt-2"><div class="h-2 bg-[#0A2342] rounded" style="width:20%"></div></div>
                    </div>
                    <button class="px-3 py-1 rounded-lg border flex items-center gap-1" onclick="downloadCertificate('SDGs และความยั่งยืน')">
                      <i data-lucide="download" class="w-4 h-4"></i> รับเกียรติบัตร
                    </button>
                  </div>
                </div>

                <h4 class="font-semibold mt-6">ประวัติการเรียนรู้</h4>
                <ul class="mt-2 space-y-2 text-sm">
                  <li class="p-3 bg-gray-50 rounded-lg"><b>2025-08-05</b> – ผ่านแบบทดสอบบทที่ 2 (Digital Marketing 101)</li>
                  <li class="p-3 bg-gray-50 rounded-lg"><b>2025-08-08</b> – ส่งโปรเจ็กต์ย่อย (การสร้างธุรกิจเบื้องต้น)</li>
                </ul>
              </div>

              <div class="bg-white rounded-xl shadow p-4 border">
                <h4 class="font-semibold mb-3">สถิติเวลาการเรียน</h4>
                <canvas id="studyHoursChart" height="220"></canvas>
                <h4 class="font-semibold mt-6 mb-3">สัดส่วนความคืบหน้าคอร์ส</h4>
                <canvas id="progressChart" height="220"></canvas>
              </div>
            </div>
          </main>
        </div>
      </div>
    </section>

    <!-- ===== Customer ===== -->
    <section id="view-customer" class="hidden">
      <div class="flex h-screen">
        <!-- Sidebar -->
        <aside class="w-64 text-white flex-col no-scrollbar overflow-y-auto hidden md:flex bg-[#3EB489]">
          <div class="p-6 text-center border-b border-white/30">
            <h2 class="text-2xl font-bold text-white">CUSTOMER</h2>
          </div>
          <nav class="flex-1 p-4 space-y-2">
            <button class="w-full text-left flex items-center px-4 py-3 rounded-lg hover:bg-white/20" data-tab-group="cus" data-target="cus-dashboard"><i data-lucide="layout-dashboard" class="mr-3"></i> Dashboard</button>
            <button class="w-full text-left flex items-center px-4 py-3 rounded-lg hover:bg-white/20" data-tab-group="cus" data-target="cus-shop"><i data-lucide="shopping-bag" class="mr-3"></i> ร้านค้า</button>
            <button class="w-full text-left flex items-center px-4 py-3 rounded-lg hover:bg-white/20" data-tab-group="cus" data-target="cus-events"><i data-lucide="calendar-check" class="mr-3"></i> กิจกรรม</button>
            <button class="w-full text-left flex items-center px-4 py-3 rounded-lg hover:bg-white/20" data-tab-group="cus" data-target="cus-media"><i data-lucide="book-open-check" class="mr-3"></i> รีวิว/บทความ</button>
            <button class="w-full text-left flex items-center px-4 py-3 rounded-lg hover:bg-white/20" data-tab-group="cus" data-target="cus-chat"><i data-lucide="message-square-more" class="mr-3"></i> แชทกับผู้ประกอบการ</button>
          </nav>
          <div class="p-4 border-t border-white/30">
            <!-- FIX: Corrected viewId passed to navigate() -->
            <button onclick="navigate('view-landing')" class="w-full flex items-center justify-center px-4 py-3 rounded-lg text-white bg-red-500 hover:bg-red-600 transition">
              <i data-lucide="log-out" class="mr-3"></i> ออกจากระบบ
            </button>
          </div>
        </aside>

        <!-- Main -->
        <div class="flex-1 flex flex-col bg-[#F4F4F4]">
          <!-- Topbar (ลบไอคอนตะกร้าแล้ว) -->
          <header class="flex items-center justify-between p-4 bg-white border-b">
            <!-- Header title will be dynamically updated by JS -->
            <h1 id="cus-header-title" class="text-2xl font-semibold text-gray-800">Dashboard</h1>
            <div class="flex items-center space-x-4">
              <!-- Removed bell icon for customer as per prev immersive (though it was present in user's prompt HTML) -->
              <img src="https://placehold.co/40x40/3EB489/FFFFFF?text=C" alt="C" class="w-10 h-10 rounded-full cursor-pointer border-2 border-[#3EB489]" />
            </div>
          </header>

          <main class="flex-1 p-6 md:p-8 overflow-y-auto">
            <!-- cus-dashboard -->
            <div id="cus-dashboard" data-tab-content="cus" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
              <div class="bg-white p-6 rounded-xl shadow-md flex flex-col">
                <h3 class="text-xl font-bold text-[#3EB489] mb-2">สินค้า OTOP ใหม่</h3>
                <img src="https://placehold.co/600x400/3EB489/FFFFFF?text=New+Product" class="rounded-lg mb-4 w-full h-32 object-cover" alt="New Product">
                <p class="text-gray-600 mb-4 flex-grow">ผลิตภัณฑ์สมุนไพรย่ายาย ต.ท่าเรือ</p>
                <button class="w-full bg-[#3EB489] text-white font-semibold py-2 px-4 rounded-lg hover:bg-opacity-90 transition" onclick="selectTab('cus', 'cus-shop')">ดูสินค้า</button>
              </div>
              <div class="bg-white p-6 rounded-xl shadow-md flex flex-col">
                <h3 class="text-xl font-bold text-[#3EB489] mb-2">กิจกรรมใหม่กำลังจะมาถึง</h3>
                <p class="text-gray-600 mb-4 flex-grow">Workshop จัดดอกไม้สไตล์มินิมอล วันเสาร์นี้!</p>
                <button class="w-full border-2 border-[#3EB489] text-[#3EB489] font-semibold py-2 px-4 rounded-lg hover:bg-[#3EB489] hover:text-white transition" onclick="selectTab('cus', 'cus-events')">ลงทะเบียน</button>
              </div>
              <div class="bg-white p-6 rounded-xl shadow-md flex flex-col">
                <h3 class="text-xl font-bold text-[#3EB489] mb-2">รีวิวน่าสนใจ</h3>
                <p class="text-gray-600 mb-4 flex-grow">"กลิ่นนี้ดีมากเลยค่ะ ผ่อนคลายสุดๆ" - คุณส้ม</p>
                <button class="w-full bg-[#3EB489] text-white font-semibold py-2 px-4 rounded-lg hover:bg-opacity-90 transition" onclick="selectTab('cus', 'cus-media')">อ่านรีวิวทั้งหมด</button>
              </div>
            </div>

            <!-- cus-shop (ลบปุ่มหยิบใส่ตะกร้า) -->
            <div id="cus-shop" data-tab-content="cus" class="hidden grid md:grid-cols-3 gap-6">
              <h2 class="text-2xl font-semibold text-gray-800 mb-4 col-span-full">ร้านค้าชุมชน</h2>
              <div class="bg-white rounded-xl shadow p-4 border flex flex-col">
                <img src="https://placehold.co/600x400/FFD700/0A2342?text=Babin" class="rounded-lg h-40 object-cover" alt="บ้าบิ่นท่าเรือ">
                <p class="mt-3 font-semibold">บ้าบิ่นท่าเรือ</p>
                <p class="text-sm text-gray-600">ขนมบ้าบิ่นสูตรดั้งเดิม หอมมะพร้าว</p>
                <div class="mt-auto flex items-center justify-between">
                  <p class="font-bold">฿89</p>
                  <button class="px-3 py-2 rounded-lg bg-gray-800 text-white">รายละเอียด</button>
                </div>
              </div>
              <div class="bg-white rounded-xl shadow p-4 border flex flex-col">
                <img src="https://placehold.co/600x400/0A2342/FFFFFF?text=Bonsai" class="rounded-lg h-40 object-cover" alt="ไม้ดัดไทย (ข่อย)">
                <p class="mt-3 font-semibold">ไม้ดัดไทย (ข่อย)</p>
                <p class="text-sm text-gray-600">งานฝีมือชุมชนท่าเรือ</p>
                <div class="mt-auto flex items-center justify-between">
                  <p class="font-bold">฿1200</p>
                  <button class="px-3 py-2 rounded-lg bg-gray-800 text-white">รายละเอียด</button>
                </div>
              </div>
              <div class="bg-white rounded-xl shadow p-4 border flex flex-col">
                <img src="https://placehold.co/600x400/3EB489/FFFFFF?text=Herbal" class="rounded-lg h-40 object-cover" alt="สมุนไพรอบตัว">
                <p class="mt-3 font-semibold">สมุนไพรอบตัว</p>
                <p class="text-sm text-gray-600">ผ่อนคลายจากสมุนไพรพื้นบ้าน</p>
                <div class="mt-auto flex items-center justify-between">
                  <p class="font-bold">฿250</p>
                  <button class="px-3 py-2 rounded-lg bg-gray-800 text-white">รายละเอียด</button>
                </div>
              </div>
            </div>

            <!-- cus-events -->
            <div id="cus-events" data-tab-content="cus" class="hidden bg-white rounded-xl shadow p-4 border">
              <h2 class="text-2xl font-semibold text-gray-800 mb-4">กิจกรรมชุมชน</h2>
              <ul class="space-y-3">
                <li class="p-3 border rounded-lg">Workshop ดอกไม้ • เสาร์นี้ 10:00</li>
                <li class="p-3 border rounded-lg">ทัวร์ตลาดเก่าท่าเรือ • อาทิตย์ 15:00</li>
              </ul>
            </div>

            <!-- cus-media -->
            <div id="cus-media" data-tab-content="cus" class="hidden grid lg:grid-cols-2 gap-6">
              <h2 class="text-2xl font-semibold text-gray-800 mb-4 col-span-full">รีวิวและบทความ</h2>
              <div class="bg-white rounded-xl shadow p-4 border">
                <h4 class="font-semibold mb-2">รีวิว: สมุนไพรย่ายาย</h4>
                <p class="text-sm text-gray-600">“กลิ่นหอมมาก ใช้แล้วสบายตัว” — คุณส้ม</p>
              </div>
              <div class="bg-white rounded-xl shadow p-4 border">
                <h4 class="font-semibold mb-2">บทความ: ตำนานบ้าบิ่นท่าเรือ</h4>
                <p class="text-sm text-gray-600">เล่าเรื่องราวขนมโบราณ กับการต่อยอดสู่ตลาดออนไลน์</p>
              </div>
            </div>

            <!-- cus-chat -->
            <div id="cus-chat" data-tab-content="cus" class="hidden bg-white rounded-xl shadow border">
              <h2 class="text-2xl font-semibold text-gray-800 mb-4">แชทกับผู้ประกอบการ</h2>
              <div class="p-4 border-b"><b>แชทกับผู้ประกอบการ</b></div>
              <div class="p-3">
                <div id="cus-chat-list" class="h-48 overflow-y-auto space-y-2">
                  <div class="max-w-[80%] p-2 rounded bg-gray-100">ยินดีต้อนรับสู่แชท</div>
                </div>
                <div class="flex gap-2 mt-2">
                  <input id="cus-chat-input" placeholder="พิมพ์ข้อความ…" class="flex-1 border rounded-lg px-3 py-2">
                  <button onclick="sendCusChat()" class="px-3 py-2 rounded-lg bg-[#3EB489] text-white">ส่ง</button>
                </div>
              </div>
            </div>
          </main>
        </div>
      </div>
    </section>
  </div>

  <!-- ===== Modal: Latest Courses ===== -->
  <div id="modal-latest" class="fixed inset-0 bg-black/40 items-center justify-center p-4 z-50 hidden">
    <div class="bg-white w-full max-w-3xl rounded-xl shadow-xl">
      <div class="p-4 border-b flex items-center justify-between">
        <b>คอร์สล่าสุดของฉัน</b>
        <button onclick="closeModal('modal-latest')" class="px-3 py-1 rounded-lg border">ปิด</button>
      </div>
      <div class="p-4 space-y-4">
        <!-- รายการจะผูกคลิกเพื่อไปหน้า “คอร์ส” และเล่นคลิปทันที -->
        <div class="p-4 bg-white rounded-lg border flex items-center justify-between">
          <div>
            <p class="text-sm text-gray-500">ทักษะธุรกิจ</p>
            <p class="font-semibold">การสร้างธุรกิจเบื้องต้น</p>
            <div class="w-full h-2 bg-gray-200 rounded mt-2"><div class="h-2 bg-[#0A2342] rounded" style="width:75%"></div></div>
            <p class="text-xs text-gray-500 mt-1">คลิปที่เหลือ: 3</p>
          </div>
          <button class="px-4 py-2 rounded-lg bg-[#0A2342] text-white"
                  onclick="openCourseAndPlay('biz')">เปิด</button>
        </div>
        <div class="p-4 bg-white rounded-lg border flex items-center justify-between">
          <div>
            <p class="text-sm text-gray-500">ดิจิทัล</p>
            <p class="font-semibold">Digital Marketing 101</p>
            <div class="w-full h-2 bg-gray-200 rounded mt-2"><div class="h-2 bg-[#0A2342] rounded" style="width:40%"></div></div>
            <p class="text-xs text-gray-500 mt-1">คลิปที่เหลือ: 7</p>
          </div>
          <button class="px-4 py-2 rounded-lg bg-[#0A2342] text-white"
                  onclick="openCourseAndPlay('dig')">เปิด</button>
        </div>

        <div class="mt-6 p-4 rounded-lg bg-gray-50">
          <p class="text-sm text-gray-600">ดูหมวดอื่น ๆ:</p>
          <div class="flex gap-2 mt-2 flex-wrap">
            <span class="px-3 py-1 rounded-full border">ทักษะธุรกิจ</span>
            <span class="px-3 py-1 rounded-full border">อาร์ท</span>
            <span class="px-3 py-1 rounded-full border">สังคม</span>
            <span class="px-3 py-1 rounded-full border">ดิจิทัล</span>
            <span class="px-3 py-1 rounded-full border">สิ่งแวดล้อม</span>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Template for messages -->
  <template id="mentor-msg-template"><div class="max-w-[75%] p-3 rounded-2xl"></div></template>
  <template id="org-msg-template"><div class="max-w-[80%] p-2 rounded"></div></template>
  <template id="cus-chat-msg-template"><div class="max-w-[80%] p-2 rounded"></div></template>


  <script>
    // ---------- Global State ----------
    const appState = {
        currentView: 'view-landing', // 'view-landing', 'view-entrepreneur', 'view-customer'
        entActiveTab: 'ent-dashboard',
        custActiveTab: 'cus-dashboard', // Changed to 'cus-dashboard' for consistency with new HTML
        entActivePillar: 'biz', // Default active pillar for entrepreneur courses

        // Chat messages for Mentor/Teacher
        chatMessages: {
            mentor: [
                { sender: 'mentor', text: 'สวัสดีครับ มีอะไรให้ผมช่วยไหมครับ?' },
                { sender: 'user', text: 'อยากสอบถามเรื่องคอร์สเรียนการตลาดครับ' },
                { sender: 'mentor', text: 'ได้เลยครับ คอร์สการตลาดของเราครอบคลุมตั้งแต่พื้นฐานถึงขั้นสูง คุณสนใจด้านไหนเป็นพิเศษไหมครับ?' }
            ],
            teacher: [
                { sender: 'teacher', text: 'ยินดีต้อนรับครับ ครูผู้สอนมีอะไรให้ช่วยไหมครับ?' },
            ]
        },
        // Chat messages for Organization Network
        orgChatMessages: [
            { sender: 'org', text: 'ยินดีต้อนรับสู่เครือข่ายการสอน!' },
            { sender: 'user', text: 'สวัสดีครับ มีข้อมูลอัปเดตหลักสูตรไหมครับ?' }
        ],
        // Chat messages for Customer with Entrepreneur
        cusChatMessages: [
            { sender: 'entrepreneur', text: 'สวัสดีครับ มีอะไรให้ช่วยเกี่ยวกับการสั่งซื้อสินค้าไหมครับ?' },
            { sender: 'user', text: 'สนใจบ้าบิ่นท่าเรือครับ มีบริการจัดส่งไหม?' }
        ]
    };

    // ---------- Utility Functions ----------

    /**
     * Renders Lucide icons throughout the document.
     * This needs to be called after DOM manipulation that adds new icons.
     */
    function renderLucideIcons() {
        if (typeof lucide !== 'undefined') {
            lucide.createIcons();
        }
    }

    /**
     * Updates the header title based on the active tab for Entrepreneur section.
     * @param {string} tabId The ID of the current active tab.
     */
    function updateEntrepreneurHeader(tabId) {
        const titleElement = document.getElementById('ent-header-title');
        if (!titleElement) return;
        let title = 'Dashboard';
        switch (tabId) {
            case 'ent-dashboard': title = 'แดชบอร์ด'; break;
            case 'ent-courses': title = 'คอร์สเรียน'; break;
            case 'ent-mentors': title = 'ที่ปรึกษา'; break;
            case 'ent-network': title = 'เครือข่ายการสอน'; break;
            case 'ent-profile': title = 'โปรไฟล์'; break;
            default: title = 'แดชบอร์ด'; break;
        }
        titleElement.textContent = title;
    }

    /**
     * Updates the header title based on the active tab for Customer section.
     * @param {string} tabId The ID of the current active tab.
     */
    function updateCustomerHeader(tabId) {
        const titleElement = document.getElementById('cus-header-title');
        if (!titleElement) return;
        let title = 'Dashboard';
        switch (tabId) {
            case 'cus-dashboard': title = 'แดชบอร์ด'; break;
            case 'cus-shop': title = 'ร้านค้า'; break;
            case 'cus-events': title = 'กิจกรรม'; break;
            case 'cus-media': title = 'รีวิว/บทความ'; break;
            case 'cus-chat': title = 'แชทกับผู้ประกอบการ'; break;
            default: title = 'แดชบอร์ด'; break;
        }
        titleElement.textContent = title;
    }

    // ---------- Navigation ----------
    /**
     * Navigates between main views (landing, entrepreneur, customer).
     * @param {string} viewId The ID of the view to navigate to (e.g., 'view-landing').
     */
    function navigate(viewId) {
        // Hide all main view sections first
        document.querySelectorAll('section[id^="view-"]').forEach(section => {
            if (section && section.classList) {
                section.classList.add('hidden');
            }
        });

        // Show the target view
        const targetView = document.getElementById(viewId);
        if (targetView && targetView.classList) {
            targetView.classList.remove('hidden');
        } else {
            console.error(`Error: View with ID '${viewId}' not found or cannot access classList.`);
            return; // Exit if the target view is not found
        }

        appState.currentView = viewId; // Update global state
        window.scrollTo(0,0); // Scroll to top on navigation

        // Initialize default tabs and headers for respective views
        if (viewId === 'view-entrepreneur') {
            selectTab('ent', appState.entActiveTab); // Re-select active tab to refresh its content/header
            updateEntrepreneurHeader(appState.entActiveTab);
            renderEntCourses(appState.entActivePillar); // Re-render courses on entry
            renderWeeklyCalendar(); // Render calendar on dashboard entry
            renderCharts(); // Render charts on profile entry
        } else if (viewId === 'view-customer') {
            selectTab('cus', appState.custActiveTab); // Re-select active tab to refresh its content/header
            updateCustomerHeader(appState.custActiveTab);
        }

        renderLucideIcons(); // Re-render icons after DOM changes
    }

    // ---------- Tabs ----------
    /**
     * Handles tab switching within entrepreneur or customer sections.
     * @param {string} group The group name ('ent' or 'cus').
     * @param {string} targetId The ID of the tab content to show (e.g., 'ent-dashboard').
     */
    function selectTab(group, targetId) {
        // Hide all content divs for the given group
        document.querySelectorAll(`[data-tab-content="${group}"]`).forEach(el => {
            if (el && el.classList) {
                el.classList.add('hidden');
            }
        });

        // Remove active class from all sidebar buttons for the given group
        document.querySelectorAll(`[data-tab-group="${group}"]`).forEach(btn => {
            if (btn && btn.classList) {
                btn.classList.remove('sidebar-active');
                btn.classList.remove('bg-white/10'); // Ensure hover effect is removed when inactive
            }
        });

        // Show the selected content div
        const targetElement = document.getElementById(targetId);
        if (targetElement && targetElement.classList) {
            targetElement.classList.remove('hidden');
        } else {
            console.error(`Error: Tab content with ID '${targetId}' not found or cannot access classList.`);
            return;
        }

        // Add active class to the clicked sidebar button
        const activeButton = document.querySelector(`[data-tab-group="${group}"][data-target="${targetId}"]`);
        if (activeButton && activeButton.classList) {
            activeButton.classList.add('sidebar-active');
        }

        // Update active tab in state and header
        if (group === 'ent') {
            appState.entActiveTab = targetId;
            updateEntrepreneurHeader(targetId);
            if (targetId === 'ent-mentors') {
                renderMentorChatMessages(document.getElementById('chat-target').value);
                // Reset new mentor message count if it exists
                const newMentorMsgsCount = document.getElementById('new-mentor-msgs-count');
                if (newMentorMsgsCount) newMentorMsgsCount.textContent = '0';
            } else if (targetId === 'ent-profile') {
                renderCharts(); // Re-render charts when profile tab is selected
            }
            renderPillars(); // Re-render pillars when ent-courses is selected
        } else if (group === 'cus') {
            appState.custActiveTab = targetId;
            updateCustomerHeader(targetId);
            if (targetId === 'cus-chat') {
                renderCustomerChatMessages();
            }
        }
        renderLucideIcons(); // Re-render icons for newly visible content
        window.scrollTo(0,0); // Scroll to top on tab change
    }

    // Event listener for sidebar tab buttons
    document.addEventListener('click', (e) => {
      const btn = e.target.closest('[data-tab-group]');
      if (!btn) return;
      selectTab(btn.getAttribute('data-tab-group'), btn.getAttribute('data-target'));
    });

    // ---------- Modal ----------
    function openModal(id){
        const el = document.getElementById(id);
        if (el && el.classList) {
            el.classList.remove('hidden');
            el.classList.add('flex'); // Add flex to center modal
            renderLucideIcons(); // Render icons inside modal
        }
    }
    function closeModal(id){
        const el = document.getElementById(id);
        if (el && el.classList) {
            el.classList.add('hidden');
            el.classList.remove('flex'); // Remove flex when hidden
        }
    }

    // ---------- Weekly Study Calendar (ข้อ 2) ----------
    const weekDays = ['จันทร์','อังคาร','พุธ','พฤหัสบดี','ศุกร์','เสาร์','อาทิตย์'];
    const weekHours = ['08:00','09:00','10:00','11:00','13:00','14:00','19:00','20:00'];
    const studyEvents = [
      { day: 1, time: '19:00', title: 'Digital Marketing 101' },
      { day: 3, time: '10:00', title: 'SDGs และความยั่งยืน' },
      { day: 4, time: '08:00', title: 'การสร้างธุรกิจเบื้องต้น' },
      { day: 6, time: '13:00', title: 'จิตวิทยาการขาย' }
    ]; // day: 1=จันทร์ ... 7=อาทิตย์

    /**
     * Gets an array of dates for the current week starting from Monday.
     * @param {Date} d The current date.
     * @returns {Date[]} An array of Date objects for the week.
     */
    function getWeekDates(d = new Date()){
      const day = (d.getDay() + 6) % 7; // Convert to 0 for Monday, ..., 6 for Sunday
      const monday = new Date(d);
      monday.setDate(d.getDate() - day); // Set to Monday of the current week
      return Array.from({length:7},(_,i)=> {
        const date = new Date(monday);
        date.setDate(monday.getDate() + i);
        return date;
      });
    }

    /**
     * Formats a date for display in the calendar header.
     * @param {Date} d The date to format.
     * @returns {string} Formatted date string (e.g., "จ. 05/08").
     */
    function labelDate(d){
        const dayNames = ['อา.','จ.','อ.','พ.','พฤ.','ศ.','ส.'];
        return `${dayNames[d.getDay()]} ${d.getDate().toString().padStart(2, '0')}/${(d.getMonth() + 1).toString().padStart(2, '0')}`;
    }

    /**
     * Renders the weekly study calendar on the entrepreneur dashboard.
     */
    function renderWeeklyCalendar(){
      const days = getWeekDates(new Date());
      const calendarWeekLabel = document.getElementById('calendar-week-label');
      if (calendarWeekLabel) {
        calendarWeekLabel.textContent = `สัปดาห์ ${days[0].toLocaleDateString('th-TH')} - ${days[6].toLocaleDateString('th-TH')}`;
      }

      // Update table headers for days
      days.forEach((date,i)=> {
        const dayHeader = document.getElementById('d'+(i+1));
        if (dayHeader) {
            dayHeader.textContent = labelDate(date);
        }
      });

      const tbody = document.getElementById('week-grid');
      if (!tbody) return;
      tbody.innerHTML = ''; // Clear previous rows

      weekHours.forEach(h=>{
        const tr = document.createElement('tr');
        const th = document.createElement('th');
        th.className='p-2 border text-right pr-3 align-top bg-gray-50';
        th.textContent=h;
        tr.appendChild(th);

        for(let d=1; d<=7; d++){ // Loop for each day (1=Mon, ..., 7=Sun)
          const td = document.createElement('td');
          td.className='p-2 border align-top';
          const e = studyEvents.find(ev=> ev.day===d && ev.time===h); // Find event for this day and time

          if(e){
            // If an event exists, create a button for it
            const b = document.createElement('button');
            b.className='w-full text-left px-2 py-1 rounded bg-[#0A2342] text-white hover:bg-opacity-90';
            b.textContent = e.title;
            b.onclick = ()=> { openCourseAndPlayByTitle(e.title); }; // Placeholder for playing course
            td.appendChild(b);
          }else{
            // If no event, create a clickable empty space
            const a = document.createElement('div');
            a.className='w-full h-8 rounded hover:bg-gray-100 cursor-pointer';
            a.title='คลิกเพื่อเพิ่มแผน';
            a.onclick = ()=> {
              // Simple prompt for adding a new event
              const newTitle = prompt('เพิ่มแผนเรียนที่เวลา '+h+' ของวัน'+weekDays[d-1]+' นี้:', 'หัวข้อเรียน');
              if(newTitle){
                  studyEvents.push({ day:d, time:h, title:newTitle});
                  renderWeeklyCalendar(); // Re-render calendar to show new event
              }
            };
            td.appendChild(a);
          }
          tr.appendChild(td);
        }
        tbody.appendChild(tr);
      });
    }

    // ---------- Courses (ข้อ 5 + ข้อ 4) ----------
    const YT_EMBED = (id)=> `https://www.youtube.com/embed/${id}?rel=0&modestbranding=1&playsinline=1`;
    const courseCatalog = [
      { key:'biz', name:'ทักษะธุรกิจ', sample:{ title:'การสร้างธุรกิจเบื้องต้น', yt: YT_EMBED('iHxjjiEdxhU'), desc:'ทำความเข้าใจโมเดลธุรกิจ การหาลูกค้า และการทดสอบสมมติฐานอย่างรวดเร็ว' }, videos: [{ title: 'บทนำ', url: YT_EMBED('iHxjjiEdxhU') }, { title: 'บทที่ 1: การวิเคราะห์ตลาด', url: YT_EMBED('iHxjjiEdxhU') }] },
      { key:'art', name:'อาร์ท', sample:{ title:'พื้นฐานดิจิทัลเพนต์ติ้ง', yt: YT_EMBED('iHxjjiEdxhU'), desc:'พื้นฐานดิจิทัลเพนต์ติ้งสำหรับงานโปรโมตผลิตภัณฑ์' }, videos: [{ title: 'บทนำ', url: YT_EMBED('iHxjjiEdxhU') }] },
      { key:'soc', name:'สังคม', sample:{ title:'จิตวิทยาการสื่อสารและการขาย', yt: YT_EMBED('iHxjjiEdxhU'), desc:'จิตวิทยาการสื่อสารและการขาย' }, videos: [{ title: 'บทนำ', url: YT_EMBED('iHxjjiEdxhU') }] },
      { key:'dig', name:'ดิจิทัล', sample:{ title:'Digital Marketing 101', yt: YT_EMBED('iHxjjiEdxhU'), desc:'พื้นฐานคอนเทนต์และการยิงโฆษณา' }, videos: [{ title: 'บทนำ', url: YT_EMBED('iHxjjiEdxhU') }] },
      { key:'env', name:'สิ่งแวดล้อม', sample:{ title:'รู้จัก SDGs และความยั่งยืน', yt: YT_EMBED('iHxjjiEdxhU'), desc:'รู้จัก SDGs และการออกแบบกิจกรรมชุมชนอย่างยั่งยืน' }, videos: [{ title: 'บทนำ', url: YT_EMBED('iHxjjiEdxhU') }] },
    ];

    /**
     * Renders pillar (category) buttons for the entrepreneur courses.
     */
    function renderPillars(){
      const wrap = document.getElementById('pillars');
      if (!wrap) return;
      wrap.innerHTML = ''; // Clear previous buttons

      courseCatalog.forEach(c=>{
        const btn = document.createElement('button');
        if (btn && btn.classList) {
            btn.className = 'px-4 py-2 rounded-full border transition ' + (appState.entActivePillar === c.key ? 'bg-[#0A2342] text-white' : 'bg-gray-100 text-gray-700 hover:bg-gray-200');
        }
        btn.textContent = c.name;
        btn.onclick = ()=> {
            appState.entActivePillar = c.key;
            renderPillars(); // Re-render to update active state
            renderCourses(c.key); // Render courses for the selected pillar
        };
        wrap.appendChild(btn);
      });
      renderCourses(appState.entActivePillar); // Ensure courses are rendered when pillars are rendered
    }

    /**
     * Renders course cards for the selected pillar.
     * @param {string} pillarKey The key of the selected course pillar.
     */
    function renderCourses(pillarKey){
      const area = document.getElementById('course-area');
      if (!area) return;
      area.innerHTML = ''; // Clear previous courses

      const coursesToShow = courseCatalog.filter(c => pillarKey === 'all' || c.key === pillarKey);

      if (coursesToShow.length === 0) {
          area.innerHTML = '<p class="text-gray-600 col-span-full">ไม่พบคอร์สเรียนในหมวดหมู่นี้</p>';
          return;
      }

      coursesToShow.forEach(c => {
        const card = document.createElement('div');
        if (card && card.classList) {
            card.className = 'bg-white rounded-xl shadow p-4 border flex flex-col';
        }
        card.innerHTML = `
          <h4 class="font-semibold mb-2">${c.name}</h4>
          <p class="text-sm text-gray-600 mb-3">${c.sample.desc}</p>
          <div class="aspect-video bg-gray-200 rounded-lg overflow-hidden mb-3">
              <iframe width="100%" height="100%" src="${c.sample.yt}" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
          </div>
          <p class="text-sm text-gray-500 mb-3">ดูตัวอย่างจากคลิปวิดีโอ</p>
          <button class="w-full bg-[#0A2342] text-white font-semibold py-2 px-4 rounded-lg hover:bg-opacity-90 transition mt-auto" onclick="openCourseAndPlay('${c.key}', '${c.videos[0].url}')">
              เข้าสู่คอร์สเรียน
          </button>
        `;
        area.appendChild(card);
      });
    }

    /**
     * Opens the courses tab and optionally starts playing a video.
     * @param {string} courseKey The key of the course to open.
     * @param {string} [videoUrl] Optional URL of the video to play.
     */
    function openCourseAndPlay(courseKey, videoUrl = null) {
        selectTab('ent', 'ent-courses');
        // Logic to highlight the specific course or play the video within the courses tab would go here.
        // For simplicity, we just navigate to the tab.
        // If a videoUrl is provided, you might want to embed it dynamically or navigate to a specific part of the course content.
        console.log(`Navigating to course: ${courseKey} and attempting to play video: ${videoUrl}`);
    }

    /**
     * Opens a course and plays a specific video based on its title.
     * (Placeholder for more complex integration with specific course video players)
     * @param {string} title The title of the course/video to open and play.
     */
    function openCourseAndPlayByTitle(title) {
        selectTab('ent', 'ent-courses'); // Navigate to courses tab
        console.log(`Attempting to play video for course: ${title}`);
        // In a real app, you'd find the course and video based on title and trigger its playback.
    }


    // ---------- Mentors Chat (ข้อ 3) ----------
    /**
     * Renders chat messages for the selected target (mentor/teacher).
     * @param {string} target 'mentor' or 'teacher'
     */
    function renderMentorChatMessages(target) {
        const chatContainer = document.getElementById('mentor-msgs');
        if (!chatContainer) return;
        chatContainer.innerHTML = ''; // Clear existing messages

        const messages = appState.chatMessages[target] || [];

        messages.forEach(msg => {
            const template = document.getElementById('mentor-msg-template');
            if (!template) return;
            const msgDiv = template.content.cloneNode(true).firstElementChild;

            const isUser = msg.sender === 'user';
            if (isUser) {
                msgDiv.classList.add('self-end', 'bg-[#D4EDDA]', 'text-gray-800', 'text-right');
            } else {
                msgDiv.classList.add('self-start', 'bg-gray-200', 'text-gray-700', 'text-left');
            }
            msgDiv.textContent = msg.text;
            chatContainer.appendChild(msgDiv);
        });
        chatContainer.scrollTop = chatContainer.scrollHeight; // Scroll to bottom
    }

    /**
     * Sets the chat target dropdown and switches to the mentor chat tab.
     * @param {string} target 'mentor' or 'teacher'
     */
    function openChatWith(target) {
        const chatTargetSelect = document.getElementById('chat-target');
        if (chatTargetSelect) {
            chatTargetSelect.value = target;
        }
        selectTab('ent', 'ent-mentors');
        renderMentorChatMessages(target); // Render messages for the selected target
    }

    /**
     * Sends a message in the mentor/teacher chat.
     */
    function sendMentor() {
        const input = document.getElementById('mentor-input');
        const chatTargetSelect = document.getElementById('chat-target');
        if (!input || !chatTargetSelect) return;

        const messageText = input.value.trim();
        const target = chatTargetSelect.value;

        if (messageText) {
            appState.chatMessages[target].push({ sender: 'user', text: messageText });
            renderMentorChatMessages(target); // Re-render to show user's message
            input.value = ''; // Clear input

            // Simulate response
            setTimeout(() => {
                let responseText = `สวัสดีครับ ผมได้รับข้อความของคุณ "${messageText}" แล้วครับ`;
                if (target === 'mentor') {
                    responseText = `Mentor: ขอบคุณสำหรับข้อความของคุณ "${messageText}" เดี๋ยวจะติดต่อกลับไปนะครับ`;
                } else if (target === 'teacher') {
                    responseText = `ครูผู้สอน: ได้รับข้อความ "${messageText}" แล้วครับ จะรีบตอบกลับนะครับ`;
                }
                appState.chatMessages[target].push({ sender: target, text: responseText });
                renderMentorChatMessages(target); // Re-render to show AI's response
            }, 1000);
        }
    }

    // Event listener for chat target change
    document.addEventListener('change', (e) => {
        if (e.target && e.target.id === 'chat-target') {
            renderMentorChatMessages(e.target.value);
        }
    });

    // ---------- Organization Network Chat ----------
    /**
     * Renders messages in the organization network chat.
     */
    function renderOrgChatMessages() {
        const chatContainer = document.getElementById('org-chat');
        if (!chatContainer) return;
        chatContainer.innerHTML = ''; // Clear existing messages

        appState.orgChatMessages.forEach(msg => {
            const template = document.getElementById('org-msg-template');
            if (!template) return;
            const msgDiv = template.content.cloneNode(true).firstElementChild;

            const isUser = msg.sender === 'user';
            if (isUser) {
                msgDiv.classList.add('self-end', 'bg-blue-100', 'text-gray-800', 'text-right');
            } else {
                msgDiv.classList.add('self-start', 'bg-gray-100', 'text-gray-700', 'text-left');
            }
            msgDiv.textContent = msg.text;
            chatContainer.appendChild(msgDiv);
        });
        chatContainer.scrollTop = chatContainer.scrollHeight; // Scroll to bottom
    }

    /**
     * Sends a message in the organization network chat.
     */
    function sendOrg() {
        const input = document.getElementById('org-input');
        const chatContainer = document.getElementById('org-chat');
        if (!input || !chatContainer) return;

        const messageText = input.value.trim();

        if (messageText) {
            appState.orgChatMessages.push({ sender: 'user', text: messageText });
            renderOrgChatMessages();
            input.value = '';

            setTimeout(() => {
                appState.orgChatMessages.push({ sender: 'org', text: `เครือข่าย: ได้รับข้อความ "${messageText}" แล้วครับ ขอบคุณครับ` });
                renderOrgChatMessages();
            }, 1000);
        }
    }


    // ---------- Certificate Download (จำลอง) ----------
    /**
     * Simulates downloading a certificate.
     * @param {string} courseTitle The title of the course for the certificate.
     */
    function downloadCertificate(courseTitle) {
        // In a real application, this would trigger a backend process to generate/provide a PDF or image certificate.
        alert(`กำลังดาวน์โหลดเกียรติบัตรสำหรับ: "${courseTitle}"`);
        console.log(`Simulating certificate download for: ${courseTitle}`);
    }

    // ---------- Charts (Chart.js) ----------
    let studyHoursChartInstance = null;
    let progressChartInstance = null;

    /**
     * Renders the Chart.js graphs for study hours and course progress.
     */
    function renderCharts() {
        // Study Hours Chart (Bar Chart)
        const studyHoursCtx = document.getElementById('studyHoursChart');
        if (studyHoursCtx) {
            if (studyHoursChartInstance) {
                studyHoursChartInstance.destroy(); // Destroy previous instance if it exists
            }
            studyHoursChartInstance = new Chart(studyHoursCtx, {
                type: 'bar',
                data: {
                    labels: ['สัปดาห์ 1', 'สัปดาห์ 2', 'สัปดาห์ 3', 'สัปดาห์ 4'],
                    datasets: [{
                        label: 'ชั่วโมงเรียน',
                        data: [12, 19, 3, 5],
                        backgroundColor: '#0A2342',
                        borderColor: '#0A2342',
                        borderWidth: 1,
                        borderRadius: 5,
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        y: {
                            beginAtZero: true
                        }
                    },
                    plugins: {
                        legend: {
                            display: false
                        }
                    }
                }
            });
        }

        // Progress Chart (Doughnut Chart)
        const progressCtx = document.getElementById('progressChart');
        if (progressCtx) {
            if (progressChartInstance) {
                progressChartInstance.destroy(); // Destroy previous instance if it exists
            }
            progressChartInstance = new Chart(progressCtx, {
                type: 'doughnut',
                data: {
                    labels: ['การสร้างธุรกิจเบื้องต้น', 'SDGs และความยั่งยืน', 'Digital Marketing 101'],
                    datasets: [{
                        label: 'ความคืบหน้า',
                        data: [75, 20, 40], // Example data based on current progress
                        backgroundColor: ['#0A2342', '#3EB489', '#FFD700'],
                        hoverOffset: 4
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            position: 'bottom',
                        }
                    }
                }
            });
        }
    }

    // No need for updateProgressChart separately as renderCharts will be called when tab is activated.

    // ---------- Customer Chat (ข้อ 10) ----------
    /**
     * Renders messages in the customer chat with entrepreneur.
     */
    function renderCustomerChatMessages() {
        const chatContainer = document.getElementById('cus-chat-list');
        if (!chatContainer) return;
        chatContainer.innerHTML = ''; // Clear existing messages

        appState.cusChatMessages.forEach(msg => {
            const template = document.getElementById('cus-chat-msg-template');
            if (!template) return;
            const msgDiv = template.content.cloneNode(true).firstElementChild;

            const isUser = msg.sender === 'user';
            if (isUser) {
                msgDiv.classList.add('self-end', 'bg-[#CCE5FF]', 'text-gray-800', 'text-right'); // Light blue for customer user
            } else {
                msgDiv.classList.add('self-start', 'bg-gray-200', 'text-gray-700', 'text-left');
            }
            msgDiv.textContent = msg.text;
            chatContainer.appendChild(msgDiv);
        });
        chatContainer.scrollTop = chatContainer.scrollHeight; // Scroll to bottom
    }

    /**
     * Sends a message in the customer chat.
     */
    function sendCusChat() {
        const input = document.getElementById('cus-chat-input');
        const chatContainer = document.getElementById('cus-chat-list');
        if (!input || !chatContainer) return;

        const messageText = input.value.trim();

        if (messageText) {
            appState.cusChatMessages.push({ sender: 'user', text: messageText });
            renderCustomerChatMessages();
            input.value = '';

            setTimeout(() => {
                appState.cusChatMessages.push({ sender: 'entrepreneur', text: `ผู้ประกอบการ: ได้รับข้อความ "${messageText}" แล้วครับ จะรีบตอบกลับนะครับ` });
                renderCustomerChatMessages();
            }, 1000);
        }
    }


    // ---------- Initialize on window.onload ----------
    window.onload = function() {
        renderLucideIcons(); // Initial render for all icons
        navigate('view-landing'); // Start on the landing page

        // Initial rendering for Entrepreneur sections when it might be shown
        // These are called again within navigate('view-entrepreneur') for re-initialization
        // but ensure they run on first load if ent is the default view.
        renderWeeklyCalendar();
        renderPillars(); // Initialize pillars and courses
        renderMentorChatMessages('mentor'); // Initialize mentor chat for default target
        renderOrgChatMessages(); // Initialize org chat
        renderCustomerChatMessages(); // Initialize customer chat
        // renderCharts will be called when ent-profile tab is selected
    };
  </script>
</body>
</html>
