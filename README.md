# futuremap<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FutureMap Pro – AI Định Hướng Nghề & Trường Đại Học Việt Nam</title>
    <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@300;400;600;700;800&display=swap" rel="stylesheet">
    <style>
        /* --- CSS RESET & VARIABLES --- */
        :root {
            --primary: #4f46e5; /* Tím đậm/Xanh */
            --primary-light: #818cf8; /* Tím nhạt */
            --secondary: #0ea5e9; /* Xanh dương */
            --bg-color: #f8fafc;
            --surface: #ffffff;
            --text-main: #1e293b;
            --text-muted: #64748b;
            --border-color: #e2e8f0;
            --success: #10b981;
            --warning: #f59e0b;
            --danger: #ef4444;
            --radius: 16px;
            --shadow: 0 10px 30px -5px rgba(0, 0, 0, 0.05);
            --gradient: linear-gradient(135deg, var(--primary), var(--secondary));
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        
        body {
            font-family: 'Nunito', sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* --- LAYOUT & CONTAINERS --- */
        .container { max-width: 1000px; margin: 0 auto; padding: 20px; }
        
        .header { text-align: center; padding: 40px 20px; background: var(--surface); border-radius: 0 0 var(--radius) var(--radius); box-shadow: var(--shadow); margin-bottom: 30px; position: relative; overflow: hidden; }
        .header::before { content: ''; position: absolute; top: 0; left: 0; right: 0; height: 6px; background: var(--gradient); }
        .header h1 { font-size: 2.5rem; font-weight: 800; background: var(--gradient); -webkit-background-clip: text; -webkit-text-fill-color: transparent; margin-bottom: 10px; }
        .header p { color: var(--text-muted); font-size: 1.1rem; max-width: 600px; margin: 0 auto; }

        .card { background: var(--surface); border-radius: var(--radius); padding: 30px; box-shadow: var(--shadow); margin-bottom: 30px; border: 1px solid rgba(255,255,255,0.5); }
        .card-title { font-size: 1.5rem; font-weight: 700; color: var(--primary); margin-bottom: 20px; display: flex; align-items: center; border-bottom: 2px solid var(--border-color); padding-bottom: 10px; }

        /* --- TABS --- */
        .tabs { display: flex; gap: 10px; margin-bottom: 20px; overflow-x: auto; padding-bottom: 5px; }
        .tab-btn { padding: 12px 24px; border: none; background: var(--surface); border-radius: 30px; font-weight: 700; color: var(--text-muted); cursor: pointer; transition: all 0.3s ease; box-shadow: 0 2px 5px rgba(0,0,0,0.05); white-space: nowrap; font-family: inherit; font-size: 1rem; }
        .tab-btn:hover { color: var(--primary); transform: translateY(-2px); }
        .tab-btn.active { background: var(--gradient); color: white; box-shadow: 0 5px 15px rgba(79, 70, 229, 0.3); }
        .tab-content { display: none; animation: fadeIn 0.4s ease-out forwards; }
        .tab-content.active { display: block; }

        /* --- FORMS --- */
        .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
        .grid-3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 20px; }
        
        .form-group { margin-bottom: 20px; }
        .form-label { display: block; font-weight: 600; margin-bottom: 8px; color: var(--text-main); }
        .form-control { width: 100%; padding: 12px 15px; border: 2px solid var(--border-color); border-radius: 10px; font-family: inherit; font-size: 1rem; transition: all 0.3s; background: var(--bg-color); outline: none; }
        .form-control:focus { border-color: var(--primary-light); background: var(--surface); box-shadow: 0 0 0 4px rgba(79, 70, 229, 0.1); }
        
        .range-container { display: flex; align-items: center; gap: 15px; }
        .range-slider { flex: 1; -webkit-appearance: none; height: 8px; background: #e2e8f0; border-radius: 4px; outline: none; }
        .range-slider::-webkit-slider-thumb { -webkit-appearance: none; width: 20px; height: 20px; border-radius: 50%; background: var(--primary); cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.2); transition: transform 0.1s; }
        .range-slider::-webkit-slider-thumb:hover { transform: scale(1.2); }
        .range-value { font-weight: 800; color: var(--primary); min-width: 30px; text-align: center; font-size: 1.2rem; }

        .radio-group { display: flex; gap: 15px; flex-wrap: wrap; }
        .radio-label { display: flex; align-items: center; gap: 8px; cursor: pointer; padding: 10px 15px; border: 2px solid var(--border-color); border-radius: 10px; transition: all 0.2s; font-weight: 600; }
        .radio-label input { display: none; }
        .radio-label:has(input:checked) { border-color: var(--primary); background: rgba(79, 70, 229, 0.05); color: var(--primary); }

        .btn { display: inline-flex; align-items: center; justify-content: center; padding: 14px 30px; border-radius: 12px; font-weight: 700; font-size: 1.1rem; cursor: pointer; transition: all 0.3s; border: none; font-family: inherit; width: 100%; gap: 10px; }
        .btn-primary { background: var(--gradient); color: white; box-shadow: 0 4px 15px rgba(79, 70, 229, 0.3); }
        .btn-primary:hover { transform: translateY(-3px); box-shadow: 0 8px 25px rgba(79, 70, 229, 0.4); }
        .btn-outline { background: transparent; border: 2px solid var(--primary); color: var(--primary); }
        .btn-outline:hover { background: var(--primary); color: white; }

        /* --- RESULTS SECTION --- */
        .result-box { background: linear-gradient(to right bottom, #ffffff, #f3f4f6); border: 2px solid var(--primary-light); position: relative; }
        .badge { display: inline-block; padding: 5px 12px; border-radius: 20px; font-size: 0.85rem; font-weight: 700; margin-bottom: 10px; }
        .badge-ai { background: #e0e7ff; color: var(--primary); }
        
        .insight-card { background: white; padding: 20px; border-radius: 12px; border-left: 4px solid var(--primary); margin-bottom: 15px; box-shadow: 0 2px 10px rgba(0,0,0,0.03); }
        .insight-card h4 { color: var(--text-main); margin-bottom: 5px; font-size: 1.1rem; }
        .insight-card p { color: var(--text-muted); font-size: 0.95rem; }
        
        .warning-card { border-left-color: var(--warning); }
        .success-card { border-left-color: var(--success); }

        /* --- TABLES --- */
        .data-table { width: 100%; border-collapse: collapse; margin-top: 15px; background: white; border-radius: 10px; overflow: hidden; box-shadow: 0 2px 10px rgba(0,0,0,0.03); }
        .data-table th, .data-table td { padding: 15px; text-align: left; border-bottom: 1px solid var(--border-color); }
        .data-table th { background: #f1f5f9; font-weight: 700; color: var(--text-main); }
        .data-table tr:hover { background: #f8fafc; }
        .trend-up { color: var(--success); font-weight: bold; }
        
        /* --- UTILS & ANIMATIONS --- */
        .hidden { display: none !important; }
        .text-center { text-align: center; }
        .mt-4 { margin-top: 20px; }
        .mb-2 { margin-bottom: 10px; }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(15px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .footer { text-align: center; padding: 30px; color: var(--text-muted); margin-top: 40px; border-top: 1px solid var(--border-color); }
        
        /* Responsive */
        @media (max-width: 768px) {
            .grid-2, .grid-3 { grid-template-columns: 1fr; }
            .header h1 { font-size: 2rem; }
            .card { padding: 20px; }
        }
    </style>
</head>
<body>

    <div class="container">
        <!-- Header -->
        <header class="header">
            <h1>Khám phá tương lai của bạn</h1>
            <p>Hệ thống định hướng nghề nghiệp dựa trên dữ liệu thị trường Việt Nam và phân tích cá nhân hóa bằng thuật toán giả lập AI.</p>
        </header>

        <!-- Navigation Tabs -->
        <div class="tabs">
            <button class="tab-btn active" onclick="switchTab('tab-khampha', this)">1. Khám Phá Bản Thân</button>
            <button class="tab-btn" onclick="switchTab('tab-thitruong', this)">2. Thị Trường Ngành Hot</button>
            <button class="tab-btn" onclick="switchTab('tab-truong', this)">3. So Sánh Đại Học</button>
        </div>

        <!-- TAB 1: KHÁM PHÁ BẢN THÂN (FORM + RESULT) -->
        <div id="tab-khampha" class="tab-content active">
            
            <!-- FORM INPUT -->
            <div id="survey-section" class="card">
                <div class="card-title">📝 Cung cấp dữ liệu đầu vào</div>
                <form id="ai-form" onsubmit="event.preventDefault(); analyzeData();">
                    
                    <!-- Phần 1: Học lực -->
                    <h3 class="mb-2" style="color: var(--primary);">1. Năng lực học thuật (Điểm TB lớp 12)</h3>
                    <div class="grid-3">
                        <div class="form-group">
                            <label class="form-label">Toán</label>
                            <input type="number" id="p_toan" class="form-control" min="0" max="10" step="0.1" required>
                        </div>
                        <div class="form-group">
                            <label class="form-label">Ngữ Văn</label>
                            <input type="number" id="p_van" class="form-control" min="0" max="10" step="0.1" required>
                        </div>
                        <div class="form-group">
                            <label class="form-label">Tiếng Anh</label>
                            <input type="number" id="p_anh" class="form-control" min="0" max="10" step="0.1" required>
                        </div>
                        <div class="form-group">
                            <label class="form-label">Vật Lý</label>
                            <input type="number" id="p_ly" class="form-control" min="0" max="10" step="0.1" required>
                        </div>
                        <div class="form-group">
                            <label class="form-label">Hóa Học</label>
                            <input type="number" id="p_hoa" class="form-control" min="0" max="10" step="0.1" required>
                        </div>
                        <div class="form-group">
                            <label class="form-label">Sinh Học</label>
                            <input type="number" id="p_sinh" class="form-control" min="0" max="10" step="0.1" required>
                        </div>
                    </div>

                    <!-- Phần 2: Thói quen & Tính cách -->
                    <h3 class="mb-2 mt-4" style="color: var(--primary);">2. Thói quen & Tính cách (1 - 5)</h3>
                    <div class="grid-2">
                        <div class="form-group">
                            <label class="form-label">Số giờ tự học/ngày (ngoài giờ trên lớp)</label>
                            <input type="number" id="h_study" class="form-control" min="0" max="15" required placeholder="VD: 3">
                        </div>
                        <div class="form-group">
                            <label class="form-label">Số giờ ngủ/ngày</label>
                            <input type="number" id="h_sleep" class="form-control" min="2" max="12" required placeholder="VD: 7">
                        </div>
                        
                        <div class="form-group">
                            <label class="form-label">Mức chịu áp lực (1: Thấp - 5: Rất cao)</label>
                            <div class="range-container">
                                <input type="range" id="t_pressure" class="range-slider" min="1" max="5" value="3" oninput="updateRange('val_pressure', this.value)">
                                <span class="range-value" id="val_pressure">3</span>
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="form-label">Thích làm việc với con người/giao tiếp</label>
                            <div class="range-container">
                                <input type="range" id="t_people" class="range-slider" min="1" max="5" value="3" oninput="updateRange('val_people', this.value)">
                                <span class="range-value" id="val_people">3</span>
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="form-label">Thích làm việc với Dữ liệu/Logic/Máy móc</label>
                            <div class="range-container">
                                <input type="range" id="t_logic" class="range-slider" min="1" max="5" value="3" oninput="updateRange('val_logic', this.value)">
                                <span class="range-value" id="val_logic">3</span>
                            </div>
                        </div>
                    </div>

                    <!-- Phần 3: Câu hỏi nâng cao -->
                    <h3 class="mb-2 mt-4" style="color: var(--primary);">3. Góc nhìn tương lai</h3>
                    <div class="grid-2">
                        <div class="form-group">
                            <label class="form-label">Mức lương mong muốn sau 5 năm (Triệu VNĐ/tháng)</label>
                            <input type="number" id="f_salary" class="form-control" min="5" max="200" required placeholder="VD: 20">
                        </div>
                        <div class="form-group">
                            <label class="form-label">Bạn thích môi trường làm việc nào?</label>
                            <div class="radio-group">
                                <label class="radio-label"><input type="radio" name="f_env" value="stable" checked> Ổn định, nhà nước/doanh nghiệp lớn</label>
                                <label class="radio-label"><input type="radio" name="f_env" value="dynamic"> Năng động, Startup/Tư nhân</label>
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="form-label">Sẵn sàng đi làm/học xa nhà (khác tỉnh)?</label>
                            <div class="radio-group">
                                <label class="radio-label"><input type="radio" name="f_far" value="yes" checked> Có</label>
                                <label class="radio-label"><input type="radio" name="f_far" value="no"> Không</label>
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="form-label">Bạn có sợ môi trường cạnh tranh đào thải cao?</label>
                            <div class="radio-group">
                                <label class="radio-label"><input type="radio" name="f_compete" value="yes"> Có, rất sợ</label>
                                <label class="radio-label"><input type="radio" name="f_compete" value="no" checked> Không, tôi thích thử thách</label>
                            </div>
                        </div>
                    </div>

                    <button type="submit" class="btn btn-primary mt-4">
                        🚀 Phân Tích Tương Lai Bằng AI (Giả lập)
                    </button>
                </form>
            </div>

            <!-- RESULT SECTION (Hidden by default) -->
            <div id="result-section" class="card result-box hidden">
                <span class="badge badge-ai">✨ FutureMap Pro Analysis</span>
                <div class="card-title">Báo Cáo Định Hướng Cá Nhân Hóa</div>
                
                <div style="background: white; padding: 20px; border-radius: 12px; margin-bottom: 20px;">
                    <h4 style="color: var(--primary); margin-bottom: 10px;">👤 Hồ sơ năng lực của bạn:</h4>
                    <p id="res-profile" style="color: var(--text-muted);"></p>
                </div>

                <h4 class="mb-2">🎯 Top 3 Ngành Phù Hợp Nhất Dành Cho Bạn:</h4>
                <div id="res-top-careers">
                    <!-- Injected via JS -->
                </div>

                <div class="grid-2 mt-4">
                    <div class="insight-card success-card">
                        <h4>🔥 Ngành tiềm năng cao (VN Market)</h4>
                        <p id="res-potential-career" style="font-weight: bold; color: var(--text-main); margin-top: 5px;"></p>
                        <p id="res-potential-desc" style="font-size: 0.9rem; margin-top: 5px;"></p>
                    </div>
                    
                    <div class="insight-card warning-card">
                        <h4>⚠️ Cảnh báo rủi ro</h4>
                        <p id="res-warning-career" style="font-weight: bold; color: var(--text-main); margin-top: 5px;"></p>
                        <p id="res-warning-desc" style="font-size: 0.9rem; margin-top: 5px;"></p>
                    </div>
                </div>

                <div style="background: #f1f5f9; padding: 20px; border-radius: 12px; margin-top: 20px;">
                    <h4 style="color: var(--text-main); margin-bottom: 10px;">🗺️ Lộ trình cải thiện 6 tháng tới (Tư vấn chuyên gia):</h4>
                    <ul id="res-roadmap" style="padding-left: 20px; color: var(--text-muted); line-height: 1.8;">
                        <!-- Injected via JS -->
                    </ul>
                </div>

                <div class="text-center mt-4">
                    <button class="btn btn-outline" style="width: auto;" onclick="reAnalyze()">🔄 Làm lại bài test</button>
                    <button class="btn btn-primary" style="width: auto; margin-left: 10px;" onclick="downloadPDF()">📥 Tải báo cáo PDF</button>
                </div>
            </div>
        </div>

        <!-- TAB 2: THỊ TRƯỜNG NGÀNH HOT -->
        <div id="tab-thitruong" class="tab-content card">
            <div class="card-title">📈 Top Ngành Tăng Trưởng Mạnh Tại Việt Nam (2025 - 2030)</div>
            <p style="color: var(--text-muted); margin-bottom: 15px;">Dữ liệu mô phỏng dựa trên báo cáo thị trường lao động, giúp bạn nắm bắt xu hướng tuyển dụng.</p>
            
            <div style="overflow-x: auto;">
                <table class="data-table">
                    <thead>
                        <tr>
                            <th>Ngành Nghề</th>
                            <th>Lương Khởi Điểm TB</th>
                            <th>Mức Độ Cạnh Tranh</th>
                            <th>Xu Hướng 3-5 Năm Tới</th>
                        </tr>
                    </thead>
                    <tbody id="market-table-body">
                        <!-- Rendered via JS -->
                    </tbody>
                </table>
            </div>
        </div>

        <!-- TAB 3: SO SÁNH ĐẠI HỌC -->
        <div id="tab-truong" class="tab-content card">
            <div class="card-title">🏫 Tra Cứu & So Sánh Trường Đại Học</div>
            
            <div class="grid-2 mb-2">
                <div class="form-group">
                    <label class="form-label">Chọn Nhóm Ngành</label>
                    <select id="uni-group-select" class="form-control" onchange="renderUniOptions()">
                        <option value="it">Công nghệ thông tin / Phần mềm</option>
                        <option value="eco">Kinh tế / Quản trị kinh doanh</option>
                        <option value="lang">Ngôn ngữ / Truyền thông</option>
                        <option value="med">Y Dược / Sinh học</option>
                    </select>
                </div>
                <div class="form-group">
                    <label class="form-label">Chọn Trường Đại Học</label>
                    <select id="uni-school-select" class="form-control" onchange="renderUniDetail()">
                        <!-- Rendered via JS -->
                    </select>
                </div>
            </div>

            <div id="uni-detail-box" style="background: #f8fafc; border: 1px solid var(--border-color); border-radius: 12px; padding: 25px; margin-top: 20px;">
                <!-- Rendered via JS -->
            </div>
        </div>

        <!-- Footer -->
        <footer class="footer">
            <p><strong>FutureMap Pro</strong> - Định hướng hôm nay, Kiến tạo ngày mai.</p>
            <p style="font-size: 0.9rem; margin-top: 5px;">Hệ thống mô phỏng phục vụ mục đích tham khảo cho học sinh THPT.</p>
        </footer>

    </div>

    <!-- --- JAVASCRIPT LOGIC --- -->
    <script>
        // --- UTILS ---
        function updateRange(id, val) {
            document.getElementById(id).innerText = val;
        }

        function switchTab(tabId, btnElement) {
            // Hide all tabs
            document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
            document.querySelectorAll('.tab-btn').forEach(el => el.classList.remove('active'));
            // Show selected
            document.getElementById(tabId).classList.add('active');
            btnElement.classList.add('active');
        }

        function downloadPDF() {
            alert("Đang tạo file PDF... \n(Đây là tính năng mô phỏng. Trong thực tế, hệ thống sẽ sử dụng thư viện như jsPDF để xuất file báo cáo chi tiết cho bạn!)");
        }

        function reAnalyze() {
            document.getElementById('result-section').classList.add('hidden');
            document.getElementById('survey-section').classList.remove('hidden');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // --- MOCK DATA ---
        const marketData = [
            { name: "Trí tuệ nhân tạo (AI) & Kỹ sư Dữ liệu", salary: "15 - 35 triệu", comp: "Rất Cao", trend: "Tăng phi mã (Top 1)" },
            { name: "Digital Marketing & Thương mại điện tử", salary: "10 - 25 triệu", comp: "Khốc Liệt", trend: "Tăng trưởng ổn định" },
            { name: "Logistics & Quản lý chuỗi cung ứng", salary: "10 - 20 triệu", comp: "Trung bình", trend: "Tiềm năng bứt phá" },
            { name: "Công nghệ Sinh học & Y tế số", salary: "12 - 30 triệu", comp: "Trung bình", trend: "Nhu cầu ngầm lớn" },
            { name: "Chăm sóc sức khỏe tâm lý & Nhân sự", salary: "9 - 20 triệu", comp: "Thấp", trend: "Tăng đều đặn" }
        ];

        const uniDatabase = {
            "it": [
                { id: "hcmut", name: "ĐH Bách Khoa TP.HCM (HCMUT)", score: "27.5 - 28.5", rate: "98%", comp: "Rất khốc liệt", review: "Môi trường học thuật đỉnh cao, áp lực cực lớn. Sinh viên ra trường có nền tảng tư duy sâu, được săn đón bởi các tập đoàn lớn." },
                { id: "fpt", name: "Đại học FPT", score: "Xét học bạ / Thi riêng", rate: "96%", comp: "Trung bình", review: "Chương trình sát thực tế doanh nghiệp, bắt buộc học tiếng Anh và OJT (thực tập). Học phí khá cao nhưng cơ sở vật chất tốt." },
                { id: "uit", name: "ĐH Công nghệ Thông tin (UIT)", score: "26.0 - 28.0", rate: "97%", comp: "Cao", review: "Chuyên sâu hoàn toàn về IT. Phong trào code và thi đấu học thuật rất mạnh." }
            ],
            "eco": [
                { id: "neu", name: "ĐH Kinh tế Quốc dân (NEU)", score: "27.0 - 28.5", rate: "95%", comp: "Rất khốc liệt", review: "Trường top đầu về kinh tế miền Bắc. Sinh viên cực kỳ năng động, network cựu sinh viên siêu mạnh." },
                { id: "ueh", name: "ĐH Kinh tế TP.HCM (UEH)", score: "26.5 - 28.0", rate: "95%", comp: "Cao", review: "Chương trình học hiện đại, liên tục đổi mới. Môi trường cạnh tranh, phong trào CLB sinh viên sôi nổi." },
                { id: "rmit", name: "ĐH RMIT Việt Nam", score: "Xét tuyển IELTS/Học bạ", rate: "90% (tại VN & Quốc tế)", comp: "Thấp", review: "Môi trường quốc tế 100%, cơ sở vật chất chuẩn 5 sao. Phù hợp nếu gia đình có điều kiện tài chính vững vàng." }
            ],
            "lang": [
                { id: "hanu", name: "ĐH Hà Nội (HANU)", score: "35.0 - 37.0 (Thang 40)", rate: "92%", comp: "Cao", review: "Cái nôi đào tạo ngoại ngữ. Học 100% bằng ngoại ngữ chuyên ngành, sinh viên rất tự tin và năng động." },
                { id: "ussh", name: "ĐH Khoa học Xã hội & Nhân văn", score: "26.0 - 29.0", rate: "88%", comp: "Cao", review: "Học thuật chuyên sâu, đào tạo bài bản về tư duy ngôn ngữ và báo chí truyền thông. Thích hợp cho người hướng nội sâu sắc." }
            ],
            "med": [
                { id: "ydhcm", name: "ĐH Y Dược TP.HCM", score: "27.0 - 29.5", rate: "100%", comp: "Siêu khốc liệt", review: "Ngôi trường mơ ước của dân khối B. Học cực kỳ vất vả, áp lực thi cử liên tục nhưng đầu ra đảm bảo." },
                { id: "pnt", name: "ĐH Y khoa Phạm Ngọc Thạch", score: "26.5 - 28.5", rate: "100%", comp: "Rất khốc liệt", review: "Chất lượng đào tạo xuất sắc, đặc biệt ưu tiên cho thí sinh có hộ khẩu TP.HCM (trước đây) và hiện tại đang mở rộng." }
            ]
        };

        // Initialize Market Table
        function renderMarketData() {
            const tbody = document.getElementById('market-table-body');
            let html = '';
            marketData.forEach(item => {
                html += `
                    <tr>
                        <td style="font-weight: 600; color: var(--primary);">${item.name}</td>
                        <td>${item.salary}</td>
                        <td>${item.comp}</td>
                        <td class="trend-up">${item.trend}</td>
                    </tr>
                `;
            });
            tbody.innerHTML = html;
        }

        // Initialize Uni Selectors
        function renderUniOptions() {
            const group = document.getElementById('uni-group-select').value;
            const schoolSelect = document.getElementById('uni-school-select');
            const schools = uniDatabase[group];
            
            let html = '';
            schools.forEach((school, index) => {
                html += `<option value="${index}">${school.name}</option>`;
            });
            schoolSelect.innerHTML = html;
            renderUniDetail(); // Render the first one by default
        }

        function renderUniDetail() {
            const group = document.getElementById('uni-group-select').value;
            const schoolIdx = document.getElementById('uni-school-select').value;
            const school = uniDatabase[group][schoolIdx];
            
            const detailBox = document.getElementById('uni-detail-box');
            detailBox.innerHTML = `
                <h3 style="color: var(--primary); margin-bottom: 15px; font-size: 1.3rem;">${school.name}</h3>
                <div class="grid-2">
                    <div>
                        <p style="margin-bottom: 8px;"><strong>Điểm chuẩn dự kiến:</strong> <span style="color: var(--danger); font-weight: bold;">${school.score}</span></p>
                        <p style="margin-bottom: 8px;"><strong>Tỷ lệ có việc làm:</strong> <span style="color: var(--success); font-weight: bold;">${school.rate}</span></p>
                        <p><strong>Mức độ cạnh tranh:</strong> <span>${school.comp}</span></p>
                    </div>
                    <div>
                        <p><strong>💡 Đánh giá từ chuyên gia:</strong></p>
                        <p style="color: var(--text-muted); font-style: italic; margin-top: 5px;">"${school.review}"</p>
                    </div>
                </div>
            `;
        }

        // Run inits on load
        window.onload = () => {
            renderMarketData();
            renderUniOptions();
        };

        // --- CORE AI LOGIC (SIMULATION) ---
        function analyzeData() {
            // 1. Lấy dữ liệu
            const toan = parseFloat(document.getElementById('p_toan').value);
            const van = parseFloat(document.getElementById('p_van').value);
            const anh = parseFloat(document.getElementById('p_anh').value);
            const ly = parseFloat(document.getElementById('p_ly').value);
            const hoa = parseFloat(document.getElementById('p_hoa').value);
            const sinh = parseFloat(document.getElementById('p_sinh').value);

            const h_study = parseInt(document.getElementById('h_study').value);
            const h_sleep = parseInt(document.getElementById('h_sleep').value);
            
            const press = parseInt(document.getElementById('t_pressure').value);
            const people = parseInt(document.getElementById('t_people').value);
            const logic = parseInt(document.getElementById('t_logic').value);
            
            const salary = parseInt(document.getElementById('f_salary').value);
            const env = document.querySelector('input[name="f_env"]:checked').value; // stable / dynamic
            const far = document.querySelector('input[name="f_far"]:checked').value; // yes / no
            const fearCompete = document.querySelector('input[name="f_compete"]:checked').value; // yes / no

            // 2. Tính điểm nhóm (Trung bình)
            const scoreTech = (toan + ly + hoa) / 3;
            const scoreSocial = (van + anh) / 2;
            const scoreBio = (sinh + hoa) / 2;
            const maxScore = Math.max(scoreTech, scoreSocial, scoreBio);

            // 3. Phân tích Profile
            let profileText = `Bạn có thế mạnh nổi trội ở khối `;
            let domType = "";
            if (maxScore === scoreTech) { profileText += "Kỹ thuật - Tự nhiên. "; domType = "tech"; }
            else if (maxScore === scoreSocial) { profileText += "Xã hội - Ngôn ngữ. "; domType = "social"; }
            else { profileText += "Sinh học - Y dược. "; domType = "bio"; }

            if (h_study >= 4 && h_sleep <= 6) profileText += "Bạn là người cực kỳ chăm chỉ, sẵn sàng cày cuốc. ";
            if (logic >= 4) profileText += "Tư duy logic của bạn sắc bén. ";
            if (people >= 4) profileText += "Bạn có kỹ năng kết nối và làm việc với con người rất tốt. ";
            if (salary > 30) profileText += "Bạn có tham vọng tài chính lớn. ";

            // 4. Logic chọn ngành
            let topCareers = [];
            let potential = {};
            let warning = {};

            if (domType === "tech") {
                if (logic >= 4 && fearCompete === "no") {
                    topCareers = [
                        {name: "Khoa học Dữ liệu / AI", desc: "Đón đầu xu hướng, lương cao, phù hợp tư duy logic sắc bén."},
                        {name: "Kỹ sư Phần mềm (Software Engineer)", desc: "Môi trường năng động, thu nhập tốt nếu sẵn sàng cạnh tranh."},
                        {name: "Tự động hóa / Robotics", desc: "Ứng dụng vật lý, toán học vào máy móc công nghiệp tương lai."}
                    ];
                    potential = {name: "An toàn thông tin (Cybersecurity)", desc: "Ngành đang thiếu hụt nhân sự trầm trọng tại VN khi chuyển đổi số tăng cao."};
                } else {
                    topCareers = [
                        {name: "Kỹ sư Cơ khí / Điện tử", desc: "Công việc cốt lõi, ổn định, nhu cầu luôn có."},
                        {name: "Kỹ thuật Ô tô", desc: "Ngành đang lên tại VN với sự đầu tư của các tập đoàn lớn."},
                        {name: "Quản lý Dự án Công nghệ", desc: "Kết hợp tư duy kỹ thuật và khả năng quản lý nếu bạn không muốn code 100%."}
                    ];
                    potential = {name: "Kỹ sư Vi mạch (Semiconductor)", desc: "Việt Nam đang đón sóng đầu tư bán dẫn toàn cầu, cơ hội lớn trong 5 năm tới."};
                }
                warning = {name: "Thiết kế đồ họa thuần túy", desc: "Bạn mạnh về logic hơn là bay bổng nghệ thuật, ngành này có thể làm bạn thấy gò bó và mau chán."};
            } 
            else if (domType === "social") {
                if (people >= 4 && env === "dynamic") {
                    topCareers = [
                        {name: "Digital Marketing / Truyền thông", desc: "Sáng tạo, năng động, mức lương mở tùy năng lực."},
                        {name: "Quan hệ Công chúng (PR)", desc: "Phát huy tối đa khả năng giao tiếp và xử lý tình huống."},
                        {name: "Quản trị Nhân sự (HR)", desc: "Làm việc trực tiếp với con người, xây dựng văn hóa doanh nghiệp."}
                    ];
                    potential = {name: "Sáng tạo nội dung (Content Creator/KOL)", desc: "Ngành công nghiệp tỷ đô mới, nhưng đòi hỏi sự nhạy bén cực cao."};
                } else {
                    topCareers = [
                        {name: "Biên - Phiên dịch / Sư phạm Ngoại ngữ", desc: "Môi trường học thuật, thu nhập ổn định và có thể làm thêm dễ dàng."},
                        {name: "Luật sư / Pháp chế Doanh nghiệp", desc: "Cần tư duy ngôn ngữ chính xác, môi trường chuyên nghiệp, ổn định."},
                        {name: "Tâm lý học", desc: "Nhu cầu tư vấn tâm lý đang tăng cao trong xã hội hiện đại."}
                    ];
                    potential = {name: "Logistics / Xuất nhập khẩu", desc: "Sử dụng tiếng Anh rất nhiều, ngành xương sống của kinh tế VN hiện nay."};
                }
                if (fearCompete === "yes") {
                    warning = {name: "Sales B2B / Kinh doanh", desc: "Dù giao tiếp tốt nhưng áp lực doanh số và cạnh tranh cực cao sẽ làm bạn stress nặng."};
                } else {
                    warning = {name: "Kế toán / Kiểm toán", desc: "Công việc lặp lại, khô khan với con số, dễ làm người thích giao tiếp cảm thấy ngột ngạt."};
                }
            }
            else { // bio
                if (press >= 4 && toan >= 7) {
                    topCareers = [
                        {name: "Bác sĩ Đa khoa / Răng Hàm Mặt", desc: "Đỉnh cao của khối B, thu nhập và địa vị xã hội cao nhưng học cực khổ."},
                        {name: "Dược sĩ lâm sàng", desc: "Môi trường làm việc chuyên nghiệp, cơ hội làm cho tập đoàn đa quốc gia."},
                        {name: "Công nghệ Sinh học", desc: "Nghiên cứu vacxin, y tế thế hệ mới."}
                    ];
                    potential = {name: "Kỹ thuật Xét nghiệm Y học", desc: "Nhu cầu kiểm tra sức khỏe, tầm soát bệnh bằng máy móc đang tăng mạnh."};
                } else {
                    topCareers = [
                        {name: "Chuyên gia Dinh dưỡng", desc: "Xu hướng eat-clean và sống khỏe đang bùng nổ."},
                        {name: "Nông nghiệp Công nghệ cao", desc: "Làm giàu từ nông nghiệp thông minh, không sợ thất nghiệp ở VN."},
                        {name: "Môi trường / Phát triển bền vững", desc: "Các tập đoàn lớn bắt buộc phải có nhân sự mảng ESG/Môi trường."}
                    ];
                    potential = {name: "Thú y / Chăm sóc thú cưng", desc: "Ngành dịch vụ hái ra tiền tại các thành phố lớn hiện nay."};
                }
                warning = {name: "Bác sĩ Ngoại khoa", desc: "Nếu bạn chịu áp lực kém (như đã chọn), việc đối mặt với sinh tử trong phòng mổ là rủi ro tâm lý rất lớn."};
            }

            // Ghi đè rủi ro nếu tham vọng cao nhưng lười
            if (salary >= 30 && h_study <= 2) {
                warning = {name: "Tất cả các ngành thu nhập cao", desc: "Bạn đặt mục tiêu lương rất cao (>" + salary + "tr) nhưng số giờ tự học/nỗ lực hiện tại quá ít. Hãy thay đổi thói quen ngay!"};
            }

            // 5. Build HTML & Render
            document.getElementById('res-profile').innerText = profileText;
            
            let careersHTML = '';
            topCareers.forEach((c, idx) => {
                careersHTML += `
                    <div class="insight-card">
                        <h4 style="color: var(--primary);">#${idx+1}. ${c.name}</h4>
                        <p>${c.desc}</p>
                    </div>
                `;
            });
            document.getElementById('res-top-careers').innerHTML = careersHTML;

            document.getElementById('res-potential-career').innerText = potential.name;
            document.getElementById('res-potential-desc').innerText = potential.desc;

            document.getElementById('res-warning-career').innerText = warning.name;
            document.getElementById('res-warning-desc').innerText = warning.desc;

            // Roadmap
            let roadmapHTML = `
                <li><strong>Tháng 1-2:</strong> Tập trung nâng cao điểm môn ${domType === 'tech' ? 'Toán/Lý' : domType === 'social' ? 'Anh văn' : 'Sinh học'} để lấy lợi thế xét tuyển đại học.</li>
                <li><strong>Tháng 3-4:</strong> ${anh < 7 ? 'Cấp tốc cải thiện tiếng Anh giao tiếp, đây là kỹ năng sinh tồn cho mục tiêu lương ' + salary + ' triệu của bạn.' : 'Bắt đầu tìm hiểu sâu về các trường đại học đào tạo top ngành gợi ý ở trên.'}</li>
                <li><strong>Tháng 5-6:</strong> Luyện đề thi và giữ tinh thần thoải mái. ${press < 3 ? 'Hãy tập yoga hoặc thiền để tăng khả năng chịu áp lực phòng thi.' : 'Với khả năng chịu áp lực tốt, hãy tự tin vào bản lĩnh của mình.'}</li>
            `;
            document.getElementById('res-roadmap').innerHTML = roadmapHTML;

            // Switch view
            document.getElementById('survey-section').classList.add('hidden');
            const resBox = document.getElementById('result-section');
            resBox.classList.remove('hidden');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }
    </script>
</body>
</html>
