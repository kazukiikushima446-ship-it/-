# -<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>体験見学予約サイト</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@300;400;500;600;700&display=swap');
    body { font-family: 'Noto Sans JP', sans-serif; }
    .calendar-day { transition: all 0.2s ease; }
    .calendar-day:hover { transform: translateY(-2px); box-shadow: 0 4px 12px rgba(0,0,0,0.15); }
    .time-slot { transition: all 0.2s ease; }
    .time-slot:hover { transform: translateY(-1px); }
    .selected { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; }
    .form-section { animation: fadeInUp 0.6s ease-out; }
    @keyframes fadeInUp { from {opacity:0; transform: translateY(20px);} to {opacity:1; transform: translateY(0);} }
    .badge { font-size: 10px; padding: 2px 6px; border-radius: 9999px; }
    .disabled-slot { opacity: 0.5; cursor: not-allowed; }
  </style>
</head>
<body class="bg-gradient-to-br from-blue-50 to-indigo-100 min-h-screen">
  <div class="container mx-auto px-4 py-8 max-w-4xl">
    <!-- ヘッダー -->
    <div class="text-center mb-12">
      <h1 class="text-4xl font-bold text-gray-800 mb-4">🏢 体験見学予約</h1>
      <p class="text-lg text-gray-600">お気軽にご見学ください。最適な日時をお選びいただけます。</p>
      <div class="mt-4">
        <button onclick="toggleAdminPanel()" class="text-sm text-gray-500 hover:text-gray-700 underline" aria-controls="adminPanel" aria-expanded="false">
          管理者パネル
        </button>
      </div>
    </div>

    <!-- 管理者パネル -->
    <div id="adminPanel" class="bg-white rounded-2xl shadow-xl p-8 mb-8 hidden" aria-live="polite">
      <div class="flex items-center justify-between mb-6">
        <h2 class="text-2xl font-semibold text-gray-800 flex items-center">👨‍💼 管理者パネル - 予約一覧</h2>
        <div class="flex gap-2">
          <button onclick="exportReservations()" class="bg-green-600 hover:bg-green-700 text-white font-semibold py-2 px-4 rounded-lg">
            📊 CSV出力
          </button>
          <button onclick="exportJSON()" class="bg-sky-600 hover:bg-sky-700 text-white font-semibold py-2 px-4 rounded-lg">
            📦 JSON出力
          </button>
          <button onclick="printPanel()" class="bg-gray-700 hover:bg-black text-white font-semibold py-2 px-4 rounded-lg">
            🖨 印刷
          </button>
        </div>
      </div>

      <!-- 予約統計 -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-6">
        <div class="bg-blue-50 rounded-lg p-4 text-center">
          <div class="text-2xl font-bold text-blue-600" id="totalReservations">0</div>
          <div class="text-sm text-gray-600">総予約数</div>
        </div>
        <div class="bg-green-50 rounded-lg p-4 text-center">
          <div class="text-2xl font-bold text-green-600" id="todayReservations">0</div>
          <div class="text-sm text-gray-600">本日の予約</div>
        </div>
        <div class="bg-purple-50 rounded-lg p-4 text-center">
          <div class="text-2xl font-bold text-purple-600" id="weekReservations">0</div>
          <div class="text-sm text-gray-600">今週の予約</div>
        </div>
      </div>

      <!-- 予約リスト -->
      <div class="overflow-x-auto">
        <table class="w-full border-collapse border border-gray-300">
          <thead>
            <tr class="bg-gray-50">
              <th class="border border-gray-300 px-4 py-2 text-left">予約日時</th>
              <th class="border border-gray-300 px-4 py-2 text-left">お名前</th>
              <th class="border border-gray-300 px-4 py-2 text-left">電話番号</th>
              <th class="border border-gray-300 px-4 py-2 text-left">人数</th>
              <th class="border border-gray-300 px-4 py-2 text-left">受給者証</th>
              <th class="border border-gray-300 px-4 py-2 text-left">操作</th>
            </tr>
          </thead>
          <tbody id="reservationList">
            <tr>
              <td colspan="6" class="border border-gray-300 px-4 py-8 text-center text-gray-500">
                予約データがありません
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- 予約フォーム -->
    <div id="reservationForm" class="bg-white rounded-2xl shadow-xl p-8">
      <!-- ステップ1: 日程選択 -->
      <div class="form-section mb-8">
        <h2 class="text-2xl font-semibold text-gray-800 mb-6 flex items-center">📅 ステップ1: 見学日を選択</h2>

        <!-- 月選択ナビゲーション -->
        <div class="flex items-center justify-between mb-6 bg-gray-50 rounded-lg p-4">
          <button onclick="changeMonth(-1)" class="bg-white hover:bg-gray-100 text-gray-700 font-semibold py-2 px-4 rounded-lg shadow transition-all duration-200">
            ← 前月
          </button>
          <h3 id="currentMonthYear" class="text-xl font-semibold text-gray-800" aria-live="polite"></h3>
          <button onclick="changeMonth(1)" class="bg-white hover:bg-gray-100 text-gray-700 font-semibold py-2 px-4 rounded-lg shadow transition-all duration-200">
            次月 →
          </button>
        </div>

        <div class="grid grid-cols-7 gap-2 mb-2">
          <div class="text-center font-semibold text-gray-600 py-2">日</div>
          <div class="text-center font-semibold text-gray-600 py-2">月</div>
          <div class="text-center font-semibold text-gray-600 py-2">火</div>
          <div class="text-center font-semibold text-gray-600 py-2">水</div>
          <div class="text-center font-semibold text-gray-600 py-2">木</div>
          <div class="text-center font-semibold text-gray-600 py-2">金</div>
          <div class="text-center font-semibold text-gray-600 py-2">土</div>
        </div>

        <div class="grid grid-cols-7 gap-2" id="dateGrid" aria-live="polite">
          <!-- 日程は動的に生成 -->
        </div>
      </div>

      <!-- ステップ2: 時間選択 -->
      <div class="form-section mb-8">
        <h2 class="text-2xl font-semibold text-gray-800 mb-6 flex items-center">⏰ ステップ2: 見学時間を選択</h2>
        <div class="grid grid-cols-2 md:grid-cols-4 gap-4" id="timeGrid" aria-live="polite">
          <!-- 時間ボタンは静的 + 予約状況で動的にDisable -->
          <button class="time-slot p-4 border-2 border-gray-200 rounded-lg hover:border-blue-400 focus:outline-none focus:ring-2 focus:ring-blue-500"
                  data-time="10:00" onclick="selectTime(this, '10:00')">
            <div class="font-semibold">10:00 - 11:00</div>
            <div class="text-sm text-gray-500">午前の部</div>
          </button>
          <button class="time-slot p-4 border-2 border-gray-200 rounded-lg hover:border-blue-400 focus:outline-none focus:ring-2 focus:ring-blue-500"
                  data-time="11:00" onclick="selectTime(this, '11:00')">
            <div class="font-semibold">11:00 - 12:00</div>
            <div class="text-sm text-gray-500">午前の部</div>
          </button>
          <button class="time-slot p-4 border-2 border-gray-200 rounded-lg hover:border-blue-400 focus:outline-none focus:ring-2 focus:ring-blue-500"
                  data-time="13:00" onclick="selectTime(this, '13:00')">
            <div class="font-semibold">13:00 - 14:00</div>
            <div class="text-sm text-gray-500">午後の部</div>
          </button>
          <button class="time-slot p-4 border-2 border-gray-200 rounded-lg hover:border-blue-400 focus:outline-none focus:ring-2 focus:ring-blue-500"
                  data-time="14:00" onclick="selectTime(this, '14:00')">
            <div class="font-semibold">14:00 - 15:00</div>
            <div class="text-sm text-gray-500">午後の部</div>
          </button>
        </div>
        <p class="text-xs text-gray-500 mt-2">※ 同一日時の重複予約はできません。</p>
      </div>

      <!-- ステップ3: お客様情報 -->
      <div class="form-section mb-8">
        <h2 class="text-2xl font-semibold text-gray-800 mb-6 flex items-center">👤 ステップ3: お客様情報</h2>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div>
            <label for="name" class="block text-sm font-medium text-gray-700 mb-2">お名前 *</label>
            <input type="text" id="name" autocomplete="name"
                   class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                   placeholder="山田太郎" required>
          </div>
          <div>
            <label for="furigana" class="block text-sm font-medium text-gray-700 mb-2">ふりがな *</label>
            <input type="text" id="furigana" inputmode="kana"
                   class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                   placeholder="やまだたろう" required>
          </div>
          <div>
            <label for="phone" class="block text-sm font-medium text-gray-700 mb-2">電話番号 *</label>
            <input type="tel" id="phone" autocomplete="tel"
                   class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                   placeholder="090-1234-5678" required>
          </div>
          <div>
            <label for="email" class="block text-sm font-medium text-gray-700 mb-2">メールアドレス *</label>
            <input type="email" id="email" autocomplete="email"
                   class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                   placeholder="example@email.com" required>
          </div>
          <div class="md:col-span-2">
            <label class="block text-sm font-medium text-gray-700 mb-2">参加人数</label>
            <select id="participants" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent">
              <option value="1" selected>1名</option>
              <option value="2">2名</option>
              <option value="3">3名</option>
              <option value="4">4名</option>
              <option value="5">5名以上</option>
            </select>
          </div>
          <div class="md:col-span-2">
            <label class="block text-sm font-medium text-gray-700 mb-2">受給者証の有無</label>
            <div class="flex gap-6">
              <label class="flex items-center">
                <input type="radio" name="certificate" value="有り" class="mr-2 text-blue-600 focus:ring-blue-500">
                <span class="text-gray-700">有り</span>
              </label>
              <label class="flex items-center">
                <input type="radio" name="certificate" value="無し" class="mr-2 text-blue-600 focus:ring-blue-500">
                <span class="text-gray-700">無し</span>
              </label>
              <label class="flex items-center">
                <input type="radio" name="certificate" value="申請中" class="mr-2 text-blue-600 focus:ring-blue-500">
                <span class="text-gray-700">申請中</span>
              </label>
            </div>
          </div>
          <div class="md:col-span-2">
            <label for="message" class="block text-sm font-medium text-gray-700 mb-2">ご質問・ご要望</label>
            <textarea id="message" rows="4"
                      class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                      placeholder="ご質問やご要望がございましたらお聞かせください"></textarea>
          </div>
          <div class="md:col-span-2">
            <label class="inline-flex items-center">
              <input id="consent" type="checkbox" class="mr-2 focus:ring-blue-500">
              <span class="text-sm text-gray-700">個人情報の取り扱いに同意します *</span>
            </label>
          </div>
        </div>
      </div>

      <!-- 予約確認 -->
      <div class="bg-gray-50 rounded-lg p-6 mb-8">
        <h3 class="text-lg font-semibold text-gray-800 mb-4">📋 予約内容確認</h3>
        <div class="space-y-2 text-gray-600">
          <div>選択日時: <span id="selectedDateTime" class="font-semibold text-blue-600">未選択</span></div>
          <div>参加人数: <span id="selectedParticipants" class="font-semibold text-blue-600">1名</span></div>
        </div>
      </div>

      <!-- 予約ボタン -->
      <div class="text-center">
        <button onclick="submitReservation()" class="bg-gradient-to-r from-blue-600 to-purple-600 hover:from-blue-700 hover:to-purple-700 text-white font-semibold py-4 px-12 rounded-full text-lg shadow-lg hover:shadow-xl transform hover:scale-105 transition-all duration-200">
          🎯 予約を確定する
        </button>
      </div>
    </div>
  </div>

  <!-- 成功モーダル -->
  <div id="successModal" class="fixed inset-0 bg-black bg-opacity-50 hidden items-center justify-center z-50">
    <div class="bg-white rounded-2xl p-8 max-w-md mx-4 text-center">
      <div class="text-6xl mb-4">✅</div>
      <h3 class="text-2xl font-bold text-gray-800 mb-4">予約完了！</h3>
      <p class="text-gray-600 mb-6">ご予約ありがとうございます。確認メールをお送りいたします。</p>
      <button onclick="closeModal()" class="bg-blue-600 hover:bg-blue-700 text-white font-semibold py-3 px-8 rounded-lg">
        閉じる
      </button>
    </div>
  </div>

  <script>
    // ===== 設定 =====
    const ADMIN_PASSWORD = 'meta1101';     // 運用時は環境変数やサーバ側判定を推奨
    const SLOT_CAPACITY = 1;               // 各時間帯の許容量（1=重複不可）
    const TIME_SLOTS = ['10:00','11:00','13:00','14:00'];

    // ===== 状態 =====
    let selectedDate = null;
    let selectedTime = null;
    let currentMonth = new Date().getMonth();
    let currentYear = new Date().getFullYear();
    let reservations = JSON.parse(localStorage.getItem('reservations')) || [];

    // ===== ユーティリティ =====
    const toJPDate = (d) => d.toLocaleString('ja-JP', { timeZone: 'Asia/Tokyo' });
    const ymd = (d) => {
      const z = new Date(d);
      const tz = new Date(z.toLocaleString('en-US', { timeZone: 'Asia/Tokyo' }));
      const y = tz.getFullYear();
      const m = String(tz.getMonth()+1).padStart(2,'0');
      const day = String(tz.getDate()).padStart(2,'0');
      return `${y}-${m}-${day}`;
    };
    const sanitizeCSV = (s='') => {
      const str = String(s);
      return (/^[=+\-@]/.test(str)) ? "'" + str : str;
    };

    function countReservations(dateStr, timeStr){
      return reservations.filter(r => r.date === dateStr && r.time === timeStr).length;
    }

    function isSlotFull(dateStr, timeStr){
      return countReservations(dateStr, timeStr) >= SLOT_CAPACITY;
    }

    // ===== カレンダー生成 =====
    function generateCalendar() {
      const dateGrid = document.getElementById('dateGrid');
      const currentMonthYear = document.getElementById('currentMonthYear');
      dateGrid.innerHTML = '';

      const monthNames = ['1月','2月','3月','4月','5月','6月','7月','8月','9月','10月','11月','12月'];
      currentMonthYear.textContent = `${currentYear}年 ${monthNames[currentMonth]}`;

      const firstDay = new Date(currentYear, currentMonth, 1);
      const lastDay = new Date(currentYear, currentMonth + 1, 0);

      // 当日0:00の基準（副作用回避）
      const startOfToday = new Date();
      startOfToday.setHours(0,0,0,0);

      // 先頭の空白
      const startDayOfWeek = firstDay.getDay();
      for (let i = 0; i < startDayOfWeek; i++) {
        const emptyCell = document.createElement('div');
        emptyCell.className = 'p-3';
        dateGrid.appendChild(emptyCell);
      }

      // 日付セル
      for (let day = 1; day <= lastDay.getDate(); day++) {
        const d = new Date(currentYear, currentMonth, day);
        const isPastDate = (new Date(d.getFullYear(), d.getMonth(), d.getDate()) < startOfToday);
        const btn = document.createElement('button');

        const dateStr = ymd(d);
        const anyFull = TIME_SLOTS.every(t => isSlotFull(dateStr, t));
        const badgeHTML = anyFull
          ? `<span class="badge bg-gray-200 text-gray-600 ml-2">満席</span>`
          : '';

        if (isPastDate) {
          btn.className = 'calendar-day p-3 text-center text-gray-400 cursor-not-allowed';
          btn.disabled = true;
        } else {
          btn.className = 'calendar-day p-3 border-2 border-gray-200 rounded-lg hover:border-blue-400 focus:outline-none focus:ring-2 focus:ring-blue-500 text-center transition-all duration-200';
          btn.onclick = () => selectDate(btn, d);
          if (anyFull) {
            btn.classList.add('disabled-slot');
            btn.title = 'この日は全時間帯が満席です';
          }
        }

        btn.innerHTML = `<div class="font-semibold">${day}</div>${badgeHTML}`;
        dateGrid.appendChild(btn);
      }

      // 日付選択後はスロット状態も更新
      refreshTimeSlots();
    }

    function changeMonth(direction) {
      currentMonth += direction;
      if (currentMonth > 11) { currentMonth = 0; currentYear++; }
      else if (currentMonth < 0) { currentMonth = 11; currentYear--; }

      // 過去の年月へ戻れない
      const today = new Date();
      if (currentYear < today.getFullYear() ||
         (currentYear === today.getFullYear() && currentMonth < today.getMonth())) {
        currentMonth = today.getMonth();
        currentYear = today.getFullYear();
      }

      // 1年先まで
      const maxDate = new Date();
      maxDate.setFullYear(maxDate.getFullYear() + 1);
      if (currentYear > maxDate.getFullYear() ||
         (currentYear === maxDate.getFullYear() && currentMonth > maxDate.getMonth())) {
        currentMonth = maxDate.getMonth();
        currentYear = maxDate.getFullYear();
      }

      generateCalendar();
    }

    function selectDate(element, date) {
      document.querySelectorAll('.calendar-day').forEach(btn => btn.classList.remove('selected'));
      element.classList.add('selected');
      selectedDate = date;
      updateSelectedDateTime();
      refreshTimeSlots();
    }

    function refreshTimeSlots(){
      const buttons = document.querySelectorAll('#timeGrid .time-slot');
      buttons.forEach(btn => {
        btn.disabled = false;
        btn.classList.remove('disabled-slot');
        btn.removeAttribute('aria-disabled');
      });

      if (!selectedDate) return;

      const dateStr = ymd(selectedDate);
      buttons.forEach(btn => {
        const t = btn.getAttribute('data-time');
        if (isSlotFull(dateStr, t)) {
          btn.disabled = true;
          btn.classList.add('disabled-slot');
          btn.setAttribute('aria-disabled','true');
          btn.title = '満席のため選択できません';
          if (selectedTime === t) { // 既に選んでいたら外す
            btn.classList.remove('selected');
            selectedTime = null;
            updateSelectedDateTime();
          }
        } else {
          btn.title = '';
        }
      });
    }

    function selectTime(element, time) {
      if (element.disabled) return;
      document.querySelectorAll('.time-slot').forEach(btn => btn.classList.remove('selected'));
      element.classList.add('selected');
      selectedTime = time;
      updateSelectedDateTime();
    }

    function updateSelectedDateTime() {
      const dateTimeElement = document.getElementById('selectedDateTime');
      if (selectedDate && selectedTime) {
        const monthDay = `${selectedDate.getMonth() + 1}月${selectedDate.getDate()}日`;
        dateTimeElement.textContent = `${monthDay} ${selectedTime}〜`;
      } else if (selectedDate) {
        const monthDay = `${selectedDate.getMonth() + 1}月${selectedDate.getDate()}日`;
        dateTimeElement.textContent = `${monthDay} (時間未選択)`;
      } else {
        dateTimeElement.textContent = '未選択';
      }
    }

    // 参加人数の確認表示
    document.addEventListener('change', (e)=>{
      if (e.target && e.target.id === 'participants') {
        document.getElementById('selectedParticipants').textContent = e.target.value + '名';
      }
    });

    // ===== 送信 =====
    function submitReservation() {
      const name = document.getElementById('name').value.trim();
      const phone = document.getElementById('phone').value.trim();
      const email = document.getElementById('email').value.trim();
      const furigana = document.getElementById('furigana').value.trim();
      const participants = document.getElementById('participants').value;
      const certificate = document.querySelector('input[name="certificate"]:checked')?.value || '未選択';
      const message = document.getElementById('message').value.trim();
      const consent = document.getElementById('consent').checked;

      if (!selectedDate || !selectedTime) {
        alert('日時を選択してください。');
        return;
      }
      if (!name || !phone || !email || !furigana) {
        alert('必須項目（お名前・ふりがな・電話・メール）を入力してください。');
        return;
      }
      // ふりがな簡易チェック（ひらがな・スペースのみ）
      if (!/^[ぁ-んー　\s]+$/.test(furigana)) {
        alert('ふりがなは「ひらがな」でご入力ください。');
        return;
      }
      // 電話の簡易チェック
      if (!/^0\d{1,4}-?\d{1,4}-?\d{3,4}$/.test(phone)) {
        alert('電話番号の形式が正しくありません（例: 090-1234-5678）。');
        return;
      }
      // メール簡易チェック
      if (!/^\S+@\S+\.\S+$/.test(email)) {
        alert('メールアドレスの形式が正しくありません。');
        return;
      }
      if (!consent) {
        alert('個人情報の取り扱いに同意が必要です。');
        return;
      }

      const dateStr = ymd(selectedDate);
      // 重複チェック
      if (isSlotFull(dateStr, selectedTime)) {
        alert('申し訳ありません。その日時は満席です。別の時間をご選択ください。');
        refreshTimeSlots();
        return;
      }

      const reservation = {
        id: Date.now(),
        date: dateStr,
        time: selectedTime,
        name,
        furigana,
        phone,
        email,
        participants,
        certificate,
        message,
        createdAt: new Date().toISOString()
      };

      reservations.push(reservation);
      localStorage.setItem('reservations', JSON.stringify(reservations));

      // 成功モーダル
      document.getElementById('successModal').classList.remove('hidden');
      document.getElementById('successModal').classList.add('flex');

      // スロットの状態更新
      refreshTimeSlots();
    }

    function closeModal() {
      document.getElementById('successModal').classList.add('hidden');
      document.getElementById('successModal').classList.remove('flex');

      // フォームリセット
      document.getElementById('reservationForm').querySelectorAll('input[type=text], input[type=tel], input[type=email], textarea').forEach(el => el.value = '');
      document.getElementById('participants').value = '1';
      document.querySelectorAll('input[name="certificate"]').forEach(r => r.checked = false);
      document.getElementById('consent').checked = false;
      document.querySelectorAll('.selected').forEach(el => el.classList.remove('selected'));
      selectedDate = null;
      selectedTime = null;
      updateSelectedDateTime();
      document.getElementById('selectedParticipants').textContent = '1名';
    }

    // ===== 管理者パネル =====
    function toggleAdminPanel() {
      const adminPanel = document.getElementById('adminPanel');
      const reservationForm = document.getElementById('reservationForm');

      if (adminPanel.classList.contains('hidden')) {
        const password = window.prompt('管理者パスワードを入力してください:');
        if (password === null) return;
        if (password !== ADMIN_PASSWORD) {
          alert('パスワードが正しくありません。');
          return;
        }
        adminPanel.classList.remove('hidden');
        reservationForm.classList.add('hidden');
        loadReservations();
      } else {
        adminPanel.classList.add('hidden');
        reservationForm.classList.remove('hidden');
      }
    }

    function loadReservations() {
      const reservationList = document.getElementById('reservationList');
      const totalReservations = document.getElementById('totalReservations');
      const todayReservations = document.getElementById('todayReservations');
      const weekReservations = document.getElementById('weekReservations');

      if (reservations.length === 0) {
        reservationList.innerHTML = `
          <tr><td colspan="6" class="border border-gray-300 px-4 py-8 text-center text-gray-500">
            予約データがありません
          </td></tr>`;
        totalReservations.textContent = '0';
        todayReservations.textContent = '0';
        weekReservations.textContent = '0';
        return;
      }

      const todayStr = ymd(new Date());
      const weekStart = new Date();
      weekStart.setDate(weekStart.getDate() - weekStart.getDay()); // 日曜は0
      const weekStartStr = ymd(weekStart);

      const todayCount = reservations.filter(r => r.date === todayStr).length;
      const weekCount = reservations.filter(r => r.date >= weekStartStr).length;

      totalReservations.textContent = reservations.length;
      todayReservations.textContent = todayCount;
      weekReservations.textContent = weekCount;

      // 新しい順
      const sorted = [...reservations].sort((a,b)=>{
        const da = new Date(`${a.date}T${a.time}:00`);
        const db = new Date(`${b.date}T${b.time}:00`);
        return db - da;
      });

      reservationList.innerHTML = sorted.map(res=>{
        const [y,m,d] = res.date.split('-').map(n=>parseInt(n,10));
        const dateStr = `${m}/${d}`;
        const timeStr = `${res.time}:00`;
        return `
          <tr class="hover:bg-gray-50">
            <td class="border border-gray-300 px-4 py-2">${dateStr} ${timeStr}</td>
            <td class="border border-gray-300 px-4 py-2">${escapeHTML(res.name)}</td>
            <td class="border border-gray-300 px-4 py-2">${escapeHTML(res.phone)}</td>
            <td class="border border-gray-300 px-4 py-2">${escapeHTML(res.participants)}名</td>
            <td class="border border-gray-300 px-4 py-2">${escapeHTML(res.certificate)}</td>
            <td class="border border-gray-300 px-4 py-2">
              <button onclick="viewReservation(${res.id})" class="bg-blue-500 hover:bg-blue-600 text-white px-2 py-1 rounded text-sm mr-1">
                詳細
              </button>
              <button onclick="deleteReservation(${res.id})" class="bg-red-500 hover:bg-red-600 text-white px-2 py-1 rounded text-sm">
                削除
              </button>
            </td>
          </tr>`;
      }).join('');
    }

    function viewReservation(id){
      const r = reservations.find(x => x.id === id);
      if (!r) return;
      const [y,m,d] = r.date.split('-').map(n=>parseInt(n,10));
      const dateStr = `${y}年${m}月${d}日`;
      const createdAtJP = new Date(r.createdAt).toLocaleString('ja-JP', { timeZone: 'Asia/Tokyo' });

      alert(`予約詳細:

日時: ${dateStr} ${r.time}:00-${String(parseInt(r.time,10)+1).padStart(2,'0')}:00
お名前: ${r.name} (${r.furigana})
電話番号: ${r.phone}
メールアドレス: ${r.email}
参加人数: ${r.participants}名
受給者証: ${r.certificate}
ご質問・ご要望: ${r.message || 'なし'}
予約日時: ${createdAtJP}`);
    }

    function deleteReservation(id){
      if (!confirm('この予約を削除しますか？')) return;
      const target = reservations.find(r => r.id === id);
      reservations = reservations.filter(r => r.id !== id);
      localStorage.setItem('reservations', JSON.stringify(reservations));
      loadReservations();

      // 削除した枠が選択中だった場合、再度スロット解放
      if (target && selectedDate && ymd(selectedDate) === target.date) {
        refreshTimeSlots();
      }
    }

    function exportReservations(){
      if (reservations.length === 0) {
        alert('出力する予約データがありません。');
        return;
      }
      const headers = ['予約日','時間','お名前','ふりがな','電話番号','メールアドレス','参加人数','受給者証','ご質問・ご要望','予約日時'];
      const rows = reservations.map(r=>{
        const [y,m,d] = r.date.split('-');
        const dateStr = `${y}/${parseInt(m,10)}/${parseInt(d,10)}`;
        const endHour = String(parseInt(r.time,10)+1).padStart(2,'0');
        const timeStr = `${r.time}:00-${endHour}:00`;
        const createdAt = new Date(r.createdAt).toLocaleString('ja-JP', { timeZone: 'Asia/Tokyo' });

        return [
          dateStr,
          timeStr,
          sanitizeCSV(r.name),
          sanitizeCSV(r.furigana),
          sanitizeCSV(r.phone),
          sanitizeCSV(r.email),
          `${r.participants}名`,
          sanitizeCSV(r.certificate),
          sanitizeCSV(r.message || ''),
          createdAt
        ];
      });

      const csvData = [headers, ...rows];
      const csvContent = csvData.map(row => row.map(field => `"${String(field).replace(/"/g,'""')}"`).join(',')).join('\n');
      const blob = new Blob(['\uFEFF' + csvContent], { type: 'text/csv;charset=utf-8;' });
      const link = document.createElement('a');
      link.href = URL.createObjectURL(blob);
      link.download = `予約一覧_${ymd(new Date())}.csv`;
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
    }

    function exportJSON(){
      const blob = new Blob([JSON.stringify(reservations, null, 2)], { type: 'application/json' });
      const link = document.createElement('a');
      link.href = URL.createObjectURL(blob);
      link.download = `reservations_${ymd(new Date())}.json`;
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
    }

    function printPanel(){
      window.print();
    }

    function escapeHTML(str=''){
      return String(str)
        .replaceAll('&','&amp;')
        .replaceAll('<','&lt;')
        .replaceAll('>','&gt;')
        .replaceAll('"','&quot;')
        .replaceAll("'","&#39;");
    }

    // 初期化
    generateCalendar();
  </script>
</body>
</html>
