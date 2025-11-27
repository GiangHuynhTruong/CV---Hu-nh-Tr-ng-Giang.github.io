# CV---Hu-nh-Tr-ng-Giang.github.io
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CV Cá Nhân - TS. Nguyễn Văn An</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;700&family=Playfair+Display:wght@600;700&display=swap');
        
        * {
            font-family: 'Roboto', sans-serif;
        }
        
        h1, h2, h3 {
            font-family: 'Playfair Display', serif;
        }
        
        .gradient-bg {
            background: linear-gradient(135deg, #e0f2fe 0%, #bae6fd 50%, #e0f2fe 100%);
        }
        
        .card-hover {
            transition: all 0.3s ease;
        }
        
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px rgba(14, 165, 233, 0.15);
        }
        
        .timeline-item::before {
            content: '';
            position: absolute;
            left: -41px;
            top: 0;
            width: 20px;
            height: 20px;
            background: linear-gradient(135deg, #0ea5e9, #0284c7);
            border-radius: 50%;
            border: 4px solid #e0f2fe;
        }
        
        .timeline-line {
            position: absolute;
            left: -32px;
            top: 20px;
            width: 2px;
            height: calc(100% + 20px);
            background: linear-gradient(to bottom, #0ea5e9, #7dd3fc);
        }
        
        .nav-link {
            position: relative;
        }
        
        .nav-link::after {
            content: '';
            position: absolute;
            bottom: -2px;
            left: 0;
            width: 0;
            height: 2px;
            background: #0ea5e9;
            transition: width 0.3s ease;
        }
        
        .nav-link:hover::after,
        .nav-link.active::after {
            width: 100%;
        }
        
        .section-title::after {
            content: '';
            display: block;
            width: 60px;
            height: 4px;
            background: linear-gradient(90deg, #0ea5e9, #7dd3fc);
            margin-top: 10px;
            border-radius: 2px;
        }
        
        .scroll-smooth {
            scroll-behavior: smooth;
        }
        
        .animate-fade-in {
            animation: fadeIn 0.6s ease-out;
        }
        
        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        .publication-card {
            border-left: 4px solid #0ea5e9;
        }
        
        .avatar-ring {
            background: linear-gradient(135deg, #0ea5e9, #0284c7, #7dd3fc);
            padding: 4px;
        }
    </style>
</head>
<body class="gradient-bg min-h-screen scroll-smooth">
    <!-- Navigation -->
    <nav class="fixed top-0 left-0 right-0 bg-white/90 backdrop-blur-md shadow-md z-50">
        <div class="max-w-6xl mx-auto px-4 py-4">
            <div class="flex justify-between items-center">
                <a href="#" class="text-xl font-bold text-sky-700">
                    <i class="fas fa-user-tie mr-2"></i>TS. Nguyễn Văn An
                </a>
                <div class="hidden md:flex space-x-8">
                    <a href="#profile" class="nav-link text-gray-700 hover:text-sky-600 font-medium">Lý lịch</a>
                    <a href="#education" class="nav-link text-gray-700 hover:text-sky-600 font-medium">Đào tạo</a>
                    <a href="#experience" class="nav-link text-gray-700 hover:text-sky-600 font-medium">Công tác</a>
                    <a href="#research" class="nav-link text-gray-700 hover:text-sky-600 font-medium">Nghiên cứu</a>
                    <a href="#contact" class="nav-link text-gray-700 hover:text-sky-600 font-medium">Liên hệ</a>
                </div>
                <button id="mobileMenuBtn" class="md:hidden text-gray-700 text-xl">
                    <i class="fas fa-bars"></i>
                </button>
            </div>
            <!-- Mobile Menu -->
            <div id="mobileMenu" class="hidden md:hidden mt-4 pb-4 border-t border-gray-200 pt-4">
                <div class="flex flex-col space-y-3">
                    <a href="#profile" class="text-gray-700 hover:text-sky-600 font-medium">Lý lịch</a>
                    <a href="#education" class="text-gray-700 hover:text-sky-600 font-medium">Đào tạo</a>
                    <a href="#experience" class="text-gray-700 hover:text-sky-600 font-medium">Công tác</a>
                    <a href="#research" class="text-gray-700 hover:text-sky-600 font-medium">Nghiên cứu</a>
                    <a href="#contact" class="text-gray-700 hover:text-sky-600 font-medium">Liên hệ</a>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="pt-28 pb-16 px-4">
        <div class="max-w-6xl mx-auto">
            <div class="bg-white rounded-3xl shadow-xl overflow-hidden card-hover">
                <div class="bg-gradient-to-r from-sky-500 to-sky-600 h-32"></div>
                <div class="px-8 pb-8 relative">
                    <div class="flex flex-col md:flex-row items-center md:items-end -mt-16 md:-mt-12">
                        <div class="avatar-ring rounded-full">
                            <div class="w-32 h-32 rounded-full bg-sky-100 flex items-center justify-center text-5xl text-sky-600 border-4 border-white">
                                <i class="fas fa-user-graduate"></i>
                            </div>
                        </div>
                        <div class="md:ml-6 mt-4 md:mt-0 text-center md:text-left md:mb-2">
                            <h1 class="text-3xl md:text-4xl font-bold text-gray-800">TS. Nguyễn Văn An</h1>
                            <p class="text-sky-600 font-medium text-lg mt-1">Giảng viên cao cấp - Nghiên cứu viên</p>
                        </div>
                        <div class="md:ml-auto mt-4 md:mt-0 md:mb-2">
                            <a href="#contact" class="inline-flex items-center px-6 py-3 bg-sky-500 hover:bg-sky-600 text-white font-medium rounded-full transition-colors">
                                <i class="fas fa-envelope mr-2"></i>Liên hệ
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Profile Section -->
    <section id="profile" class="py-12 px-4">
        <div class="max-w-6xl mx-auto">
            <h2 class="section-title text-3xl font-bold text-gray-800 mb-8">
                <i class="fas fa-id-card text-sky-500 mr-3"></i>Lý Lịch Sơ Lược
            </h2>
            <div class="grid md:grid-cols-2 gap-6">
                <div class="bg-white rounded-2xl shadow-lg p-6 card-hover">
                    <h3 class="text-xl font-semibold text-sky-700 mb-4">
                        <i class="fas fa-user mr-2"></i>Thông tin cá nhân
                    </h3>
                    <div class="space-y-3">
                        <div class="flex items-center">
                            <span class="w-40 text-gray-500 font-medium">Họ và tên:</span>
                            <span class="text-gray-800">Nguyễn Văn An</span>
                        </div>
                        <div class="flex items-center">
                            <span class="w-40 text-gray-500 font-medium">Ngày sinh:</span>
                            <span class="text-gray-800">15/03/1980</span>
                        </div>
                        <div class="flex items-center">
                            <span class="w-40 text-gray-500 font-medium">Giới tính:</span>
                            <span class="text-gray-800">Nam</span>
                        </div>
                        <div class="flex items-center">
                            <span class="w-40 text-gray-500 font-medium">Quê quán:</span>
                            <span class="text-gray-800">Hà Nội, Việt Nam</span>
                        </div>
                        <div class="flex items-center">
                            <span class="w-40 text-gray-500 font-medium">Dân tộc:</span>
                            <span class="text-gray-800">Kinh</span>
                        </div>
                        <div class="flex items-center">
                            <span class="w-40 text-gray-500 font-medium">Tôn giáo:</span>
                            <span class="text-gray-800">Không</span>
                        </div>
                    </div>
                </div>
                <div class="bg-white rounded-2xl shadow-lg p-6 card-hover">
                    <h3 class="text-xl font-semibold text-sky-700 mb-4">
                        <i class="fas fa-briefcase mr-2"></i>Thông tin công tác
                    </h3>
                    <div class="space-y-3">
                        <div class="flex items-start">
                            <span class="w-40 text-gray-500 font-medium shrink-0">Chức vụ:</span>
                            <span class="text-gray-800">Phó Trưởng Khoa</span>
                        </div>
                        <div class="flex items-start">
                            <span class="w-40 text-gray-500 font-medium shrink-0">Đơn vị:</span>
                            <span class="text-gray-800">Khoa Công nghệ Thông tin, Đại học ABC</span>
                        </div>
                        <div class="flex items-start">
                            <span class="w-40 text-gray-500 font-medium shrink-0">Học hàm:</span>
                            <span class="text-gray-800">Phó Giáo sư</span>
                        </div>
                        <div class="flex items-start">
                            <span class="w-40 text-gray-500 font-medium shrink-0">Học vị:</span>
                            <span class="text-gray-800">Tiến sĩ</span>
                        </div>
                        <div class="flex items-start">
                            <span class="w-40 text-gray-500 font-medium shrink-0">Chuyên ngành:</span>
                            <span class="text-gray-800">Khoa học Máy tính</span>
                        </div>
                        <div class="flex items-start">
                            <span class="w-40 text-gray-500 font-medium shrink-0">Lĩnh vực NC:</span>
                            <span class="text-gray-800">Trí tuệ nhân tạo, Machine Learning</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Education Section -->
    <section id="education" class="py-12 px-4">
        <div class="max-w-6xl mx-auto">
            <h2 class="section-title text-3xl font-bold text-gray-800 mb-8">
                <i class="fas fa-graduation-cap text-sky-500 mr-3"></i>Quá Trình Đào Tạo
            </h2>
            <div class="bg-white rounded-2xl shadow-lg p-8 card-hover">
                <div class="relative ml-10">
                    <!-- Timeline items -->
                    <div class="timeline-item relative pl-8 pb-8">
                        <div class="timeline-line"></div>
                        <div class="bg-sky-50 rounded-xl p-5 border border-sky-100">
                            <div class="flex flex-wrap items-center justify-between mb-2">
                                <h3 class="text-lg font-semibold text-sky-700">Tiến sĩ Khoa học Máy tính</h3>
                                <span class="bg-sky-500 text-white text-sm px-3 py-1 rounded-full">2010 - 2014</span>
                            </div>
                            <p class="text-gray-700 font-medium">Đại học Quốc gia Singapore (NUS)</p>
                            <p class="text-gray-600 mt-2">Luận án: "Deep Learning Applications in Natural Language Processing"</p>
                            <p class="text-gray-500 text-sm mt-1"><i class="fas fa-award mr-1"></i>Xếp loại: Xuất sắc</p>
                        </div>
                    </div>
                    <div class="timeline-item relative pl-8 pb-8">
                        <div class="timeline-line"></div>
                        <div class="bg-sky-50 rounded-xl p-5 border border-sky-100">
                            <div class="flex flex-wrap items-center justify-between mb-2">
                                <h3 class="text-lg font-semibold text-sky-700">Thạc sĩ Công nghệ Thông tin</h3>
                                <span class="bg-sky-500 text-white text-sm px-3 py-1 rounded-full">2005 - 2007</span>
                            </div>
                            <p class="text-gray-700 font-medium">Đại học Bách khoa Hà Nội</p>
                            <p class="text-gray-600 mt-2">Luận văn: "Xây dựng hệ thống nhận dạng tiếng Việt"</p>
                            <p class="text-gray-500 text-sm mt-1"><i class="fas fa-award mr-1"></i>Xếp loại: Giỏi</p>
                        </div>
                    </div>
                    <div class="timeline-item relative pl-8">
                        <div class="bg-sky-50 rounded-xl p-5 border border-sky-100">
                            <div class="flex flex-wrap items-center justify-between mb-2">
                                <h3 class="text-lg font-semibold text-sky-700">Cử nhân Khoa học Máy tính</h3>
                                <span class="bg-sky-500 text-white text-sm px-3 py-1 rounded-full">2001 - 2005</span>
                            </div>
                            <p class="text-gray-700 font-medium">Đại học Bách khoa Hà Nội</p>
                            <p class="text-gray-600 mt-2">Đồ án: "Ứng dụng xử lý ảnh trong nhận dạng chữ viết tay"</p>
                            <p class="text-gray-500 text-sm mt-1"><i class="fas fa-award mr-1"></i>Xếp loại: Giỏi</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Experience Section -->
    <section id="experience" class="py-12 px-4">
        <div class="max-w-6xl mx-auto">
            <h2 class="section-title text-3xl font-bold text-gray-800 mb-8">
                <i class="fas fa-briefcase text-sky-500 mr-3"></i>Quá Trình Công Tác Chuyên Môn
            </h2>
            <div class="space-y-6">
                <div class="bg-white rounded-2xl shadow-lg p-6 card-hover">
                    <div class="flex flex-col md:flex-row md:items-center">
                        <div class="flex items-center justify-center w-16 h-16 bg-sky-100 rounded-xl text-sky-600 text-2xl shrink-0">
                            <i class="fas fa-university"></i>
                        </div>
                        <div class="md:ml-6 mt-4 md:mt-0 flex-grow">
                            <div class="flex flex-wrap items-center justify-between">
                                <h3 class="text-xl font-semibold text-gray-800">Phó Trưởng Khoa CNTT</h3>
                                <span class="bg-green-100 text-green-700 text-sm px-3 py-1 rounded-full font-medium">2020 - Nay</span>
                            </div>
                            <p class="text-sky-600 font-medium">Đại học ABC</p>
                            <ul class="mt-3 text-gray-600 space-y-1">
                                <li><i class="fas fa-check text-sky-500 mr-2"></i>Quản lý và điều hành các hoạt động đào tạo của Khoa</li>
                                <li><i class="fas fa-check text-sky-500 mr-2"></i>Chủ trì các đề tài nghiên cứu khoa học cấp Bộ</li>
                                <li><i class="fas fa-check text-sky-500 mr-2"></i>Hướng dẫn NCS và học viên cao học</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <div class="bg-white rounded-2xl shadow-lg p-6 card-hover">
                    <div class="flex flex-col md:flex-row md:items-center">
                        <div class="flex items-center justify-center w-16 h-16 bg-sky-100 rounded-xl text-sky-600 text-2xl shrink-0">
                            <i class="fas fa-chalkboard-teacher"></i>
                        </div>
                        <div class="md:ml-6 mt-4 md:mt-0 flex-grow">
                            <div class="flex flex-wrap items-center justify-between">
                                <h3 class="text-xl font-semibold text-gray-800">Giảng viên cao cấp</h3>
                                <span class="bg-sky-100 text-sky-700 text-sm px-3 py-1 rounded-full font-medium">2014 - 2020</span>
                            </div>
                            <p class="text-sky-600 font-medium">Đại học ABC</p>
                            <ul class="mt-3 text-gray-600 space-y-1">
                                <li><i class="fas fa-check text-sky-500 mr-2"></i>Giảng dạy các môn: Trí tuệ nhân tạo, Machine Learning, Deep Learning</li>
                                <li><i class="fas fa-check text-sky-500 mr-2"></i>Thực hiện các đề tài nghiên cứu khoa học cấp Trường, cấp Bộ</li>
                                <li><i class="fas fa-check text-sky-500 mr-2"></i>Công bố các bài báo khoa học quốc tế</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <div class="bg-white rounded-2xl shadow-lg p-6 card-hover">
                    <div class="flex flex-col md:flex-row md:items-center">
                        <div class="flex items-center justify-center w-16 h-16 bg-sky-100 rounded-xl text-sky-600 text-2xl shrink-0">
                            <i class="fas fa-flask"></i>
                        </div>
                        <div class="md:ml-6 mt-4 md:mt-0 flex-grow">
                            <div class="flex flex-wrap items-center justify-between">
                                <h3 class="text-xl font-semibold text-gray-800">Nghiên cứu sinh</h3>
                                <span class="bg-sky-100 text-sky-700 text-sm px-3 py-1 rounded-full font-medium">2010 - 2014</span>
                            </div>
                            <p class="text-sky-600 font-medium">Đại học Quốc gia Singapore (NUS)</p>
                            <ul class="mt-3 text-gray-600 space-y-1">
                                <li><i class="fas fa-check text-sky-500 mr-2"></i>Nghiên cứu về Deep Learning và NLP</li>
                                <li><i class="fas fa-check text-sky-500 mr-2"></i>Trợ giảng các môn học về AI</li>
                                <li><i class="fas fa-check text-sky-500 mr-2"></i>Công bố bài báo tại các hội nghị quốc tế hàng đầu</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Research Section -->
    <section id="research" class="py-12 px-4">
        <div class="max-w-6xl mx-auto">
            <h2 class="section-title text-3xl font-bold text-gray-800 mb-8">
                <i class="fas fa-microscope text-sky-500 mr-3"></i>Quá Trình Nghiên Cứu Khoa Học
            </h2>
            
            <!-- Research Projects -->
            <div class="mb-10">
                <h3 class="text-2xl font-semibold text-sky-700 mb-6 flex items-center">
                    <span class="w-10 h-10 bg-sky-500 text-white rounded-lg flex items-center justify-center mr-3 text-lg">
                        <i class="fas fa-project-diagram"></i>
                    </span>
                    Các đề tài nghiên cứu khoa học đã thực hiện
                </h3>
                <div class="grid gap-4">
                    <div class="bg-white rounded-xl shadow-lg p-5 publication-card card-hover">
                        <div class="flex flex-wrap items-start justify-between mb-2">
                            <span class="bg-red-100 text-red-700 text-xs px-3 py-1 rounded-full font-medium">Cấp Nhà nước</span>
                            <span class="text-gray-500 text-sm">2022 - 2024</span>
                        </div>
                        <h4 class="text-lg font-semibold text-gray-800 mt-2">Nghiên cứu và phát triển hệ thống AI hỗ trợ chẩn đoán y tế</h4>
                        <p class="text-gray-600 mt-2">Mã số: KC.01.15/21-25 | Vai trò: Chủ nhiệm đề tài</p>
                        <p class="text-sky-600 text-sm mt-1"><i class="fas fa-check-circle mr-1"></i>Đang thực hiện</p>
                    </div>
                    <div class="bg-white rounded-xl shadow-lg p-5 publication-card card-hover">
                        <div class="flex flex-wrap items-start justify-between mb-2">
                            <span class="bg-orange-100 text-orange-700 text-xs px-3 py-1 rounded-full font-medium">Cấp Bộ</span>
                            <span class="text-gray-500 text-sm">2019 - 2021</span>
                        </div>
                        <h4 class="text-lg font-semibold text-gray-800 mt-2">Xây dựng hệ thống nhận dạng và dịch ngôn ngữ ký hiệu Việt Nam</h4>
                        <p class="text-gray-600 mt-2">Mã số: B2019-ABC-01 | Vai trò: Chủ nhiệm đề tài</p>
                        <p class="text-green-600 text-sm mt-1"><i class="fas fa-check-circle mr-1"></i>Đã nghiệm thu - Xuất sắc</p>
                    </div>
                    <div class="bg-white rounded-xl shadow-lg p-5 publication-card card-hover">
                        <div class="flex flex-wrap items-start justify-between mb-2">
                            <span class="bg-blue-100 text-blue-700 text-xs px-3 py-1 rounded-full font-medium">Cấp Trường</span>
                            <span class="text-gray-500 text-sm">2016 - 2018</span>
                        </div>
                        <h4 class="text-lg font-semibold text-gray-800 mt-2">Ứng dụng Deep Learning trong phân tích cảm xúc văn bản tiếng Việt</h4>
                        <p class="text-gray-600 mt-2">Mã số: T2016-01 | Vai trò: Chủ nhiệm đề tài</p>
                        <p class="text-green-600 text-sm mt-1"><i class="fas fa-check-circle mr-1"></i>Đã nghiệm thu - Tốt</p>
                    </div>
                </div>
            </div>

            <!-- Books -->
            <div class="mb-10">
                <h3 class="text-2xl font-semibold text-sky-700 mb-6 flex items-center">
                    <span class="w-10 h-10 bg-sky-500 text-white rounded-lg flex items-center justify-center mr-3 text-lg">
                        <i class="fas fa-book"></i>
                    </span>
                    Sách và giáo trình xuất bản
                </h3>
                <div class="grid md:grid-cols-2 gap-4">
                    <div class="bg-white rounded-xl shadow-lg p-5 card-hover">
                        <div class="flex items-start">
                            <div class="w-16 h-20 bg-gradient-to-br from-sky-400 to-sky-600 rounded-lg flex items-center justify-center text-white text-2xl shrink-0">
                                <i class="fas fa-book-open"></i>
                            </div>
                            <div class="ml-4">
                                <h4 class="font-semibold text-gray-800">Trí tuệ nhân tạo - Lý thuyết và ứng dụng</h4>
                                <p class="text-gray-600 text-sm mt-1">NXB Khoa học Kỹ thuật, 2022</p>
                                <p class="text-sky-600 text-sm mt-1">ISBN: 978-604-67-1234-5</p>
                                <span class="inline-block bg-sky-100 text-sky-700 text-xs px-2 py-1 rounded mt-2">Giáo trình</span>
                            </div>
                        </div>
                    </div>
                    <div class="bg-white rounded-xl shadow-lg p-5 card-hover">
                        <div class="flex items-start">
                            <div class="w-16 h-20 bg-gradient-to-br from-sky-400 to-sky-600 rounded-lg flex items-center justify-center text-white text-2xl shrink-0">
                                <i class="fas fa-book-open"></i>
                            </div>
                            <div class="ml-4">
                                <h4 class="font-semibold text-gray-800">Machine Learning cơ bản đến nâng cao</h4>
                                <p class="text-gray-600 text-sm mt-1">NXB Đại học Quốc gia, 2020</p>
                                <p class="text-sky-600 text-sm mt-1">ISBN: 978-604-62-5678-9</p>
                                <span class="inline-block bg-green-100 text-green-700 text-xs px-2 py-1 rounded mt-2">Sách chuyên khảo</span>
                            </div>
                        </div>
                    </div>
                    <div class="bg-white rounded-xl shadow-lg p-5 card-hover">
                        <div class="flex items-start">
                            <div class="w-16 h-20 bg-gradient-to-br from-sky-400 to-sky-600 rounded-lg flex items-center justify-center text-white text-2xl shrink-0">
                                <i class="fas fa-book-open"></i>
                            </div>
                            <div class="ml-4">
                                <h4 class="font-semibold text-gray-800">Xử lý ngôn ngữ tự nhiên với Python</h4>
                                <p class="text-gray-600 text-sm mt-1">NXB Thông tin và Truyền thông, 2019</p>
                                <p class="text-sky-600 text-sm mt-1">ISBN: 978-604-80-3456-7</p>
                                <span class="inline-block bg-sky-100 text-sky-700 text-xs px-2 py-1 rounded mt-2">Giáo trình</span>
                            </div>
                        </div>
                    </div>
                    <div class="bg-white rounded-xl shadow-lg p-5 card-hover">
                        <div class="flex items-start">
                            <div class="w-16 h-20 bg-gradient-to-br from-sky-400 to-sky-600 rounded-lg flex items-center justify-center text-white text-2xl shrink-0">
                                <i class="fas fa-book-open"></i>
                            </div>
                            <div class="ml-4">
                                <h4 class="font-semibold text-gray-800">Deep Learning - Từ lý thuyết đến thực hành</h4>
                                <p class="text-gray-600 text-sm mt-1">NXB Khoa học Kỹ thuật, 2018</p>
                                <p class="text-sky-600 text-sm mt-1">ISBN: 978-604-67-9012-3</p>
                                <span class="inline-block bg-purple-100 text-purple-700 text-xs px-2 py-1 rounded mt-2">Sách tham khảo</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Publications -->
            <div>
                <h3 class="text-2xl font-semibold text-sky-700 mb-6 flex items-center">
                    <span class="w-10 h-10 bg-sky-500 text-white rounded-lg flex items-center justify-center mr-3 text-lg">
                        <i class="fas fa-file-alt"></i>
                    </span>
                    Các công trình nghiên cứu khoa học đã công bố
                </h3>
                
                <!-- Stats -->
                <div class="grid grid-cols-2 md:grid-cols-4 gap-4 mb-6">
                    <div class="bg-white rounded-xl shadow-lg p-4 text-center card-hover">
                        <div class="text-3xl font-bold text-sky-600">25+</div>
                        <div class="text-gray-600 text-sm mt-1">Bài báo quốc tế</div>
                    </div>
                    <div class="bg-white rounded-xl shadow-lg p-4 text-center card-hover">
                        <div class="text-3xl font-bold text-sky-600">15+</div>
                        <div class="text-gray-600 text-sm mt-1">Bài báo trong nước</div>
                    </div>
                    <div class="bg-white rounded-xl shadow-lg p-4 text-center card-hover">
                        <div class="text-3xl font-bold text-sky-600">500+</div>
                        <div class="text-gray-600 text-sm mt-1">Lượt trích dẫn</div>
                    </div>
                    <div class="bg-white rounded-xl shadow-lg p-4 text-center card-hover">
                        <div class="text-3xl font-bold text-sky-600">12</div>
                        <div class="text-gray-600 text-sm mt-1">H-index</div>
                    </div>
                </div>

                <!-- Publication List -->
                <div class="bg-white rounded-2xl shadow-lg p-6">
                    <div class="flex items-center justify-between mb-4">
                        <h4 class="font-semibold text-gray-800">Một số công bố tiêu biểu</h4>
                        <div class="flex space-x-2">
                            <button class="pub-filter active px-3 py-1 rounded-full text-sm bg-sky-500 text-white" data-filter="all">Tất cả</button>
                            <button class="pub-filter px-3 py-1 rounded-full text-sm bg-gray-100 text-gray-600 hover:bg-sky-100" data-filter="international">Quốc tế</button>
                            <button class="pub-filter px-3 py-1 rounded-full text-sm bg-gray-100 text-gray-600 hover:bg-sky-100" data-filter="domestic">Trong nước</button>
                        </div>
                    </div>
                    <div class="space-y-4" id="publicationList">
                        <div class="publication-item international border-l-4 border-sky-500 pl-4 py-2">
                            <p class="text-gray-800"><span class="font-semibold">Nguyen V.A.</span>, Tran B.C., Le D.E. (2023). "A Novel Approach for Vietnamese Sentiment Analysis using Transformer-based Models". <em>IEEE Transactions on Neural Networks and Learning Systems</em>, 34(5), pp. 1234-1248.</p>
                            <div class="flex items-center mt-2 space-x-3">
                                <span class="bg-red-100 text-red-700 text-xs px-2 py-1 rounded">Q1 - IF: 14.255</span>
                                <span class="text-gray-500 text-xs"><i class="fas fa-quote-right mr-1"></i>45 citations</span>
                            </div>
                        </div>
                        <div class="publication-item international border-l-4 border-sky-500 pl-4 py-2">
                            <p class="text-gray-800"><span class="font-semibold">Nguyen V.A.</span>, Smith J., Wang L. (2022). "Deep Learning for Sign Language Recognition: A Comprehensive Survey". <em>Pattern Recognition</em>, 128, 108632.</p>
                            <div class="flex items-center mt-2 space-x-3">
                                <span class="bg-red-100 text-red-700 text-xs px-2 py-1 rounded">Q1 - IF: 8.518</span>
                                <span class="text-gray-500 text-xs"><i class="fas fa-quote-right mr-1"></i>78 citations</span>
                            </div>
                        </div>
                        <div class="publication-item international border-l-4 border-sky-500 pl-4 py-2">
                            <p class="text-gray-800"><span class="font-semibold">Nguyen V.A.</span>, Pham H.K. (2021). "Attention-based Neural Machine Translation for Vietnamese-English Language Pair". <em>Proceedings of ACL 2021</em>, pp. 3456-3467.</p>
                            <div class="flex items-center mt-2 space-x-3">
                                <span class="bg-orange-100 text-orange-700 text-xs px-2 py-1 rounded">Conference - CORE A*</span>
                                <span class="text-gray-500 text-xs"><i class="fas fa-quote-right mr-1"></i>56 citations</span>
                            </div>
                        </div>
                        <div class="publication-item domestic border-l-4 border-green-500 pl-4 py-2">
                            <p class="text-gray-800"><span class="font-semibold">Nguyễn Văn An</span>, Trần Văn Bình (2023). "Ứng dụng học sâu trong nhận dạng chữ viết tay tiếng Việt". <em>Tạp chí Khoa học và Công nghệ</em>, 61(2), tr. 45-56.</p>
                            <div class="flex items-center mt-2 space-x-3">
                                <span class="bg-green-100 text-green-700 text-xs px-2 py-1 rounded">Tạp chí trong nước</span>
                                <span class="text-gray-500 text-xs"><i class="fas fa-quote-right mr-1"></i>12 citations</span>
                            </div>
                        </div>
                        <div class="publication-item domestic border-l-4 border-green-500 pl-4 py-2">
                            <p class="text-gray-800"><span class="font-semibold">Nguyễn Văn An</span>, Lê Thị Hoa (2022). "Phát triển chatbot hỗ trợ tư vấn tuyển sinh sử dụng xử lý ngôn ngữ tự nhiên". <em>Tạp chí Công nghệ Thông tin và Truyền thông</em>, 45(3), tr. 78-89.</p>
                            <div class="flex items-center mt-2 space-x-3">
                                <span class="bg-green-100 text-green-700 text-xs px-2 py-1 rounded">Tạp chí trong nước</span>
                                <span class="text-gray-500 text-xs"><i class="fas fa-quote-right mr-1"></i>8 citations</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-12 px-4">
        <div class="max-w-6xl mx-auto">
            <h2 class="section-title text-3xl font-bold text-gray-800 mb-8">
                <i class="fas fa-envelope text-sky-500 mr-3"></i>Thông Tin Liên Hệ
            </h2>
            <div class="grid md:grid-cols-2 gap-6">
                <div class="bg-white rounded-2xl shadow-lg p-6 card-hover">
                    <h3 class="text-xl font-semibold text-sky-700 mb-6">Liên hệ trực tiếp</h3>
                    <div class="space-y-4">
                        <div class="flex items-center">
                            <div class="w-12 h-12 bg-sky-100 rounded-xl flex items-center justify-center text-sky-600">
                                <i class="fas fa-envelope text-xl"></i>
                            </div>
                            <div class="ml-4">
                                <p class="text-gray-500 text-sm">Email</p>
                                <a href="mailto:nguyenvanan@abc.edu.vn" class="text-gray-800 hover:text-sky-600">nguyenvanan@abc.edu.vn</a>
                            </div>
                        </div>
                        <div class="flex items-center">
                            <div class="w-12 h-12 bg-sky-100 rounded-xl flex items-center justify-center text-sky-600">
                                <i class="fas fa-phone text-xl"></i>
                            </div>
                            <div class="ml-4">
                                <p class="text-gray-500 text-sm">Điện thoại</p>
                                <a href="tel:+84912345678" class="text-gray-800 hover:text-sky-600">+84 912 345 678</a>
                            </div>
                        </div>
                        <div class="flex items-center">
                            <div class="w-12 h-12 bg-sky-100 rounded-xl flex items-center justify-center text-sky-600">
                                <i class="fas fa-map-marker-alt text-xl"></i>
                            </div>
                            <div class="ml-4">
                                <p class="text-gray-500 text-sm">Địa chỉ</p>
                                <p class="text-gray-800">Phòng 301, Nhà A1, Đại học ABC, Hà Nội</p>
                            </div>
                        </div>
                    </div>
                    <div class="mt-6 pt-6 border-t border-gray-100">
                        <p class="text-gray-600 mb-4">Kết nối qua mạng xã hội:</p>
                        <div class="flex space-x-3">
                            <a href="#" class="w-10 h-10 bg-sky-500 hover:bg-sky-600 rounded-lg flex items-center justify-center text-white transition-colors">
                                <i class="fab fa-google-scholar"></i>
                            </a>
                            <a href="#" class="w-10 h-10 bg-sky-500 hover:bg-sky-600 rounded-lg flex items-center justify-center text-white transition-colors">
                                <i class="fab fa-researchgate"></i>
                            </a>
                            <a href="#" class="w-10 h-10 bg-sky-500 hover:bg-sky-600 rounded-lg flex items-center justify-center text-white transition-colors">
                                <i class="fab fa-linkedin-in"></i>
                            </a>
                            <a href="#" class="w-10 h-10 bg-sky-500 hover:bg-sky-600 rounded-lg flex items-center justify-center text-white transition-colors">
                                <i class="fab fa-github"></i>
                            </a>
                        </div>
                    </div>
                </div>
                <div class="bg-white rounded-2xl shadow-lg p-6 card-hover">
                    <h3 class="text-xl font-semibold text-sky-700 mb-6">Gửi tin nhắn</h3>
                    <form id="contactForm" class="space-y-4">
                        <div>
                            <label class="block text-gray-600 text-sm mb-1">Họ và tên</label>
                            <input type="text" class="w-full px-4 py-2 border border-gray-200 rounded-lg focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-100" placeholder="Nhập họ và tên" required>
                        </div>
                        <div>
                            <label class="block text-gray-600 text-sm mb-1">Email</label>
                            <input type="email" class="w-full px-4 py-2 border border-gray-200 rounded-lg focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-100" placeholder="Nhập email" required>
                        </div>
                        <div>
                            <label class="block text-gray-600 text-sm mb-1">Nội dung</label>
                            <textarea rows="4" class="w-full px-4 py-2 border border-gray-200 rounded-lg focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-100 resize-none" placeholder="Nhập nội dung tin nhắn" required></textarea>
                        </div>
                        <button type="submit" class="w-full py-3 bg-sky-500 hover:bg-sky-600 text-white font-medium rounded-lg transition-colors">
                            <i class="fas fa-paper-plane mr-2"></i>Gửi tin nhắn
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-8 mt-12">
        <div class="max-w-6xl mx-auto px-4 text-center">
            <p class="text-gray-400">© 2024 TS. Nguyễn Văn An. All rights reserved.</p>
            <p class="text-gray-500 text-sm mt-2">Designed with <i class="fas fa-heart text-red-400"></i> for academic excellence</p>
        </div>
    </footer>

    <!-- Back to top button -->
    <button id="backToTop" class="fixed bottom-6 right-6 w-12 h-12 bg-sky-500 hover:bg-sky-600 text-white rounded-full shadow-lg flex items-center justify-center opacity-0 invisible transition-all duration-300">
        <i class="fas fa-arrow-up"></i>
    </button>

    <script>
        // Mobile menu toggle
        const mobileMenuBtn = document.getElementById('mobileMenuBtn');
        const mobileMenu = document.getElementById('mobileMenu');
        
        mobileMenuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // Close mobile menu when clicking on a link
        mobileMenu.querySelectorAll('a').forEach(link => {
            link.addEventListener('click', () => {
                mobileMenu.classList.add('hidden');
            });
        });

        // Back to top button
        const backToTop = document.getElementById('backToTop');
        
        window.addEventListener('scroll', () => {
            if (window.scrollY > 300) {
                backToTop.classList.remove('opacity-0', 'invisible');
                backToTop.classList.add('opacity-100', 'visible');
            } else {
                backToTop.classList.add('opacity-0', 'invisible');
                backToTop.classList.remove('opacity-100', 'visible');
            }
        });

        backToTop.addEventListener('click', () => {
            window.scrollTo({ top: 0, behavior: 'smooth' });
        });

        // Publication filter
        const filterBtns = document.querySelectorAll('.pub-filter');
        const publications = document.querySelectorAll('.publication-item');

        filterBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                // Update active state
                filterBtns.forEach(b => {
                    b.classList.remove('bg-sky-500', 'text-white');
                    b.classList.add('bg-gray-100', 'text-gray-600');
                });
                btn.classList.remove('bg-gray-100', 'text-gray-600');
                btn.classList.add('bg-sky-500', 'text-white');

                // Filter publications
                const filter = btn.dataset.filter;
                publications.forEach(pub => {
                    if (filter === 'all') {
                        pub.style.display = 'block';
                    } else if (pub.classList.contains(filter)) {
                        pub.style.display = 'block';
                    } else {
                        pub.style.display = 'none';
                    }
                });
            });
        });

        // Contact form submission
        document.getElementById('contactForm').addEventListener('submit', (e) => {
            e.preventDefault();
            alert('Cảm ơn bạn đã gửi tin nhắn! Tôi sẽ phản hồi sớm nhất có thể.');
            e.target.reset();
        });

        // Smooth scroll for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    const offset = 80;
                    const targetPosition = target.getBoundingClientRect().top + window.pageYOffset - offset;
                    window.scrollTo({
                        top: targetPosition,
                        behavior: 'smooth'
                    });
                }
            });
        });

        // Active nav link on scroll
        const sections = document.querySelectorAll('section[id]');
        const navLinks = document.querySelectorAll('.nav-link');

        window.addEventListener('scroll', () => {
            let current = '';
            sections.forEach(section => {
                const sectionTop = section.offsetTop - 100;
                if (window.scrollY >= sectionTop) {
                    current = section.getAttribute('id');
                }
            });

            navLinks.forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('href') === `#${current}`) {
                    link.classList.add('active');
                }
            });
        });
    </script>
</body>
</html>
