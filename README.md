<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Budget vs Actual Dashboard</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        .glass-effect {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }
        
        .gradient-bg {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }
        
        .card-hover {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        
        .card-hover:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.2);
        }
        
        .progress-bar {
            transition: width 0.5s ease-in-out;
        }
        
        .alert-shake {
            animation: shake 0.5s ease-in-out;
        }
        
        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-5px); }
            75% { transform: translateX(5px); }
        }
        
        .fade-in {
            animation: fadeIn 0.5s ease-in;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .tab-btn.active {
            background: rgba(255, 255, 255, 0.2);
            color: white;
        }

        .tab-btn:hover {
            background: rgba(255, 255, 255, 0.1);
        }

        .status-ok { color: #10B981; }
        .status-warning { color: #F59E0B; }
        .status-danger { color: #EF4444; }
    </style>
</head>
<body class="gradient-bg min-h-screen">
    <!-- Header -->
    <header class="glass-effect text-white p-6 mb-8">
        <div class="container mx-auto">
            <div class="flex items-center justify-between flex-wrap">
                <div class="flex items-center space-x-3">
                    <i class="fas fa-chart-line text-3xl"></i>
                    <h1 class="text-2xl md:text-3xl font-bold">Budget vs Actual Dashboard</h1>
                </div>
                <div class="text-right mt-2 md:mt-0">
                    <p class="text-sm opacity-75">Minggu: <span id="currentWeek">Week 1, 2025</span></p>
                    <p class="text-sm opacity-75">Tanggal: <span id="currentDate">1 Jan 2025</span></p>
                </div>
            </div>
        </div>
    </header>

    <div class="container mx-auto px-4 pb-8">
        <!-- Navigation Tabs -->
        <div class="glass-effect rounded-lg p-2 mb-8">
            <nav class="flex flex-wrap space-x-1 md:space-x-2">
                <button onclick="showTab('dashboard')" class="tab-btn active px-3 md:px-6 py-3 rounded-lg text-white font-medium transition-all text-sm md:text-base">
                    <i class="fas fa-tachometer-alt mr-1 md:mr-2"></i>Dashboard
                </button>
                <button onclick="showTab('projects')" class="tab-btn px-3 md:px-6 py-3 rounded-lg text-white font-medium transition-all text-sm md:text-base">
                    <i class="fas fa-project-diagram mr-1 md:mr-2"></i>Projects
                </button>
                <button onclick="showTab('timeentry')" class="tab-btn px-3 md:px-6 py-3 rounded-lg text-white font-medium transition-all text-sm md:text-base">
                    <i class="fas fa-clock mr-1 md:mr-2"></i>Time Entry
                </button>
                <button onclick="showTab('reports')" class="tab-btn px-3 md:px-6 py-3 rounded-lg text-white font-medium transition-all text-sm md:text-base">
                    <i class="fas fa-chart-bar mr-1 md:mr-2"></i>Reports
                </button>
            </nav>
        </div>

        <!-- Dashboard Tab -->
        <div id="dashboard-tab" class="tab-content">
            <!-- Summary Cards -->
            <div class="grid grid-cols-2 md:grid-cols-4 gap-4 md:gap-6 mb-8">
                <div class="glass-effect rounded-lg p-4 md:p-6 card-hover">
                    <div class="flex items-center justify-between">
                        <div>
                            <p class="text-white text-xs md:text-sm opacity-75">Total Projects</p>
                            <p class="text-white text-xl md:text-2xl font-bold" id="totalProjects">3</p>
                        </div>
                        <i class="fas fa-project-diagram text-2xl md:text-3xl text-blue-300"></i>
                    </div>
                </div>
                
                <div class="glass-effect rounded-lg p-4 md:p-6 card-hover">
                    <div class="flex items-center justify-between">
                        <div>
                            <p class="text-white text-xs md:text-sm opacity-75">Budget (Week)</p>
                            <p class="text-white text-xl md:text-2xl font-bold" id="totalBudget">75h</p>
                        </div>
                        <i class="fas fa-coins text-2xl md:text-3xl text-yellow-300"></i>
                    </div>
                </div>
                
                <div class="glass-effect rounded-lg p-4 md:p-6 card-hover">
                    <div class="flex items-center justify-between">
                        <div>
                            <p class="text-white text-xs md:text-sm opacity-75">Actual (Week)</p>
                            <p class="text-white text-xl md:text-2xl font-bold" id="totalActual">0h</p>
                        </div>
                        <i class="fas fa-clock text-2xl md:text-3xl text-green-300"></i>
                    </div>
                </div>
                
                <div class="glass-effect rounded-lg p-4 md:p-6 card-hover">
                    <div class="flex items-center justify-between">
                        <div>
                            <p class="text-white text-xs md:text-sm opacity-75">Utilization</p>
                            <p class="text-white text-xl md:text-2xl font-bold" id="budgetUtilization">0%</p>
                        </div>
                        <i class="fas fa-percentage text-2xl md:text-3xl text-purple-300"></i>
                    </div>
                </div>
            </div>

            <!-- Charts Row -->
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 md:gap-8 mb-8">
                <div class="glass-effect rounded-lg p-4 md:p-6">
                    <h3 class="text-white text-lg font-semibold mb-4">Budget vs Actual by Project</h3>
                    <div class="h-64 md:h-80">
                        <canvas id="budgetChart"></canvas>
                    </div>
                </div>
                
                <div class="glass-effect rounded-lg p-4 md:p-6">
                    <h3 class="text-white text-lg font-semibold mb-4">Weekly Trend</h3>
                    <div class="h-64 md:h-80">
                        <canvas id="trendChart"></canvas>
                    </div>
                </div>
            </div>

            <!-- Project Status List -->
            <div class="glass-effect rounded-lg p-4 md:p-6">
                <h3 class="text-white text-lg font-semibold mb-4">Project Status This Week</h3>
                <div id="projectStatusList" class="space-y-4">
                    <!-- Dynamic content will be loaded here -->
                </div>
            </div>
        </div>

        <!-- Projects Tab -->
        <div id="projects-tab" class="tab-content hidden">
            <div class="glass-effect rounded-lg p-4 md:p-6 mb-6">
                <h3 class="text-white text-lg font-semibold mb-4">Add New Project</h3>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                    <input type="text" id="projectName" placeholder="Project Name" 
                           class="px-4 py-3 rounded-lg bg-white/20 text-white placeholder-white/70 border border-white/30 focus:outline-none focus:ring-2 focus:ring-blue-400">
                    <input type="number" id="weeklyBudget" placeholder="Weekly Budget (hours)" min="1" max="168"
                           class="px-4 py-3 rounded-lg bg-white/20 text-white placeholder-white/70 border border-white/30 focus:outline-none focus:ring-2 focus:ring-blue-400">
                    <button onclick="addProject()" class="px-6 py-3 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors font-medium">
                        <i class="fas fa-plus mr-2"></i>Add Project
                    </button>
                </div>
            </div>

            <div class="glass-effect rounded-lg p-4 md:p-6">
                <h3 class="text-white text-lg font-semibold mb-4">Current Projects</h3>
                <div class="overflow-x-auto">
                    <table class="w-full text-white">
                        <thead>
                            <tr class="border-b border-white/20">
                                <th class="text-left py-3 px-2 md:px-4 text-sm md:text-base">Project Name</th>
                                <th class="text-left py-3 px-2 md:px-4 text-sm md:text-base">Weekly Budget</th>
                                <th class="text-left py-3 px-2 md:px-4 text-sm md:text-base">Current Usage</th>
                                <th class="text-left py-3 px-2 md:px-4 text-sm md:text-base">Status</th>
                                <th class="text-left py-3 px-2 md:px-4 text-sm md:text-base">Actions</th>
                            </tr>
                        </thead>
                        <tbody id="projectsList">
                            <!-- Dynamic content -->
                        </tbody>
                    </table>
                </div>
            </div>
        </div>

        <!-- Time Entry Tab -->
        <div id="timeentry-tab" class="tab-content hidden">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 md:gap-8">
                <!-- Time Entry Form -->
                <div class="glass-effect rounded-lg p-4 md:p-6">
                    <h3 class="text-white text-lg font-semibold mb-4">Log Time Entry</h3>
                    <form id="timeEntryForm" class="space-y-4">
                        <div>
                            <label class="block text-white text-sm font-medium mb-2">Date</label>
                            <input type="date" id="entryDate" required
                                   class="w-full px-4 py-3 rounded-lg bg-white/20 text-white border border-white/30 focus:outline-none focus:ring-2 focus:ring-blue-400">
                        </div>
                        
                        <div>
                            <label class="block text-white text-sm font-medium mb-2">Worker Name</label>
                            <input type="text" id="workerName" placeholder="Enter worker name" required
                                   class="w-full px-4 py-3 rounded-lg bg-white/20 text-white placeholder-white/70 border border-white/30 focus:outline-none focus:ring-2 focus:ring-blue-400">
                        </div>
                        
                        <div>
                            <label class="block text-white text-sm font-medium mb-2">Project</label>
                            <select id="projectSelect" required
                                    class="w-full px-4 py-3 rounded-lg bg-white/20 text-white border border-white/30 focus:outline-none focus:ring-2 focus:ring-blue-400">
                                <option value="">Select Project</option>
                            </select>
                        </div>
                        
                        <div>
                            <label class="block text-white text-sm font-medium mb-2">Hours Worked</label>
                            <input type="number" id="hoursWorked" placeholder="Max 8 hours per day" min="0.5" max="8" step="0.5" required
                                   class="w-full px-4 py-3 rounded-lg bg-white/20 text-white placeholder-white/70 border border-white/30 focus:outline-none focus:ring-2 focus:ring-blue-400">
                        </div>
                        
                        <div>
                            <label class="block text-white text-sm font-medium mb-2">Description (Optional)</label>
                            <textarea id="workDescription" placeholder="What was accomplished?" rows="3"
                                     class="w-full px-4 py-3 rounded-lg bg-white/20 text-white placeholder-white/70 border border-white/30 focus:outline-none focus:ring-2 focus:ring-blue-400"></textarea>
                        </div>
                        
                        <button type="submit" class="w-full px-6 py-3 bg-green-600 text-white rounded-lg hover:bg-green-700 transition-colors font-medium">
                            <i class="fas fa-save mr-2"></i>Log Time Entry
                        </button>
                    </form>
                </div>

                <!-- Today's Entries -->
                <div class="glass-effect rounded-lg p-4 md:p-6">
                    <h3 class="text-white text-lg font-semibold mb-4">Today's Time Entries</h3>
                    <div id="todayEntries" class="space-y-3">
                        <p class="text-white/70 text-center py-4">No entries for today</p>
                    </div>
                </div>
            </div>

            <!-- Recent Entries -->
            <div class="glass-effect rounded-lg p-4 md:p-6 mt-6 md:mt-8">
                <h3 class="text-white text-lg font-semibold mb-4">Recent Time Entries</h3>
                <div class="overflow-x-auto">
                    <table class="w-full text-white">
                        <thead>
                            <tr class="border-b border-white/20">
                                <th class="text-left py-3 px-2 md:px-4 text-sm md:text-base">Date</th>
                                <th class="text-left py-3 px-2 md:px-4 text-sm md:text-base">Worker</th>
                                <th class="text-left py-3 px-2 md:px-4 text-sm md:text-base">Project</th>
                                <th class="text-left py-3 px-2 md:px-4 text-sm md:text-base">Hours</th>
                                <th class="text-left py-3 px-2 md:px-4 text-sm md:text-base">Actions</th>
                            </tr>
                        </thead>
                        <tbody id="recentEntriesList">
                            <tr><td colspan="5" class="text-center py-8 text-white/70">No time entries yet</td></tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>

        <!-- Reports Tab -->
        <div id="reports-tab" class="tab-content hidden">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 md:gap-8 mb-8">
                <!-- Filter Controls -->
                <div class="glass-effect rounded-lg p-4 md:p-6">
                    <h3 class="text-white text-lg font-semibold mb-4">Report Filters</h3>
                    <div class="space-y-4">
                        <div>
                            <label class="block text-white text-sm font-medium mb-2">Date Range</label>
                            <div class="grid grid-cols-2 gap-2">
                                <input type="date" id="reportStartDate"
                                       class="px-4 py-3 rounded-lg bg-white/20 text-white border border-white/30 focus:outline-none focus:ring-2 focus:ring-blue-400">
                                <input type="date" id="reportEndDate"
                                       class="px-4 py-3 rounded-lg bg-white/20 text-white border border-white/30 focus:outline-none focus:ring-2 focus:ring-blue-400">
                            </div>
                        </div>
                        
                        <div>
                            <label class="block text-white text-sm font-medium mb-2">Project Filter</label>
                            <select id="reportProjectFilter"
                                    class="w-full px-4 py-3 rounded-lg bg-white/20 text-white border border-white/30 focus:outline-none focus:ring-2 focus:ring-blue-400">
                                <option value="">All Projects</option>
                            </select>
                        </div>
                        
                        <button onclick="generateReport()" class="w-full px-6 py-3 bg-purple-600 text-white rounded-lg hover:bg-purple-700 transition-colors font-medium">
                            <i class="fas fa-chart-bar mr-2"></i>Generate Report
                        </button>
                    </div>
                </div>

                <!-- Export Options -->
                <div class="glass-effect rounded-lg p-4 md:p-6">
                    <h3 class="text-white text-lg font-semibold mb-4">Export Options</h3>
                    <div class="space-y-4">
                        <button onclick="exportToCSV()" class="w-full px-6 py-3 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors font-medium">
                            <i class="fas fa-file-csv mr-2"></i>Export to CSV
                        </button>
                        <button onclick="printReport()" class="w-full px-6 py-3 bg-gray-600 text-white rounded-lg hover:bg-gray-700 transition-colors font-medium">
                            <i class="fas fa-print mr-2"></i>Print Report
                        </button>
                    </div>
                </div>
            </div>

            <!-- Report Results -->
            <div class="glass-effect rounded-lg p-4 md:p-6">
                <h3 class="text-white text-lg font-semibold mb-4">Report Results</h3>
                <div id="reportResults">
                    <p class="text-white/70 text-center py-8">Generate a report to see results here</p>
                </div>
            </div>
        </div>
    </div>

    <!-- Toast Notifications -->
    <div id="toastContainer" class="fixed top-4 right-4 z-50 space-y-2">
        <!-- Dynamic toast notifications -->
    </div>

    <!-- Confirmation Modal -->
    <div id="confirmModal" class="fixed inset-0 bg-black/50 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="glass-effect rounded-lg p-6 max-w-md w-full">
            <h3 class="text-white text-lg font-semibold mb-4">Confirm Action</h3>
            <p id="confirmMessage" class="text-white/80 mb-6">Are you sure?</p>
            <div class="flex space-x-4">
                <button onclick="hideConfirmModal()" class="flex-1 px-4 py-2 bg-gray-600 text-white rounded-lg hover:bg-gray-700 transition-colors">
                    Cancel
                </button>
                <button id="confirmButton" class="flex-1 px-4 py-2 bg-red-600 text-white rounded-lg hover:bg-red-700 transition-colors">
                    Confirm
                </button>
            </div>
        </div>
    </div>

    <script>
        // Global variables
        let projects = [];
        let timeEntries = [];
        let activeTab = 'dashboard';
        let budgetChart = null;
        let trendChart = null;

        // Initialize the application
        document.addEventListener('DOMContentLoaded', function() {
            console.log('Initializing app...');
            initializeApp();
        });

        function initializeApp() {
            // Load data from localStorage
            loadData();
            
            // Add sample data if none exists
            if (projects.length === 0) {
                projects = [
                    { id: 1, name: 'MEL Project', weeklyBudget: 30 },
                    { id: 2, name: 'LainA Project', weeklyBudget: 25 },
                    { id: 3, name: 'LainB Project', weeklyBudget: 20 }
                ];
                saveData();
            }

            // Set default date to today
            const today = new Date();
            document.getElementById('entryDate').valueAsDate = today;
            
            // Set report dates
            const endDate = new Date();
            const startDate = new Date();
            startDate.setDate(endDate.getDate() - 30);
            document.getElementById('reportStartDate').valueAsDate = startDate;
            document.getElementById('reportEndDate').valueAsDate = endDate;
            
            updateCurrentDateTime();
            updateDashboard();
            updateProjectsList();
            updateProjectSelects();
            updateRecentEntries();
            updateTodayEntries();
            
            // Set up form submission
            setupFormHandlers();
            
            console.log('App initialized successfully');
        }

        function setupFormHandlers() {
            const form = document.getElementById('timeEntryForm');
            if (form) {
                form.addEventListener('submit', handleTimeEntrySubmit);
            }
        }

        function loadData() {
            try {
                const savedProjects = localStorage.getItem('projects');
                const savedEntries = localStorage.getItem('timeEntries');
                
                if (savedProjects) {
                    projects = JSON.parse(savedProjects);
                }
                if (savedEntries) {
                    timeEntries = JSON.parse(savedEntries);
                }
            } catch (error) {
                console.error('Error loading data:', error);
                projects = [];
                timeEntries = [];
            }
        }

        function saveData() {
            try {
                localStorage.setItem('projects', JSON.stringify(projects));
                localStorage.setItem('timeEntries', JSON.stringify(timeEntries));
            } catch (error) {
                console.error('Error saving data:', error);
                showToast('Error saving data', 'error');
            }
        }

        function updateCurrentDateTime() {
            const now = new Date();
            
            // Update current date
            const dateElement = document.getElementById('currentDate');
            if (dateElement) {
                dateElement.textContent = now.toLocaleDateString('id-ID');
            }
            
            // Calculate and update week number
            const weekElement = document.getElementById('currentWeek');
            if (weekElement) {
                const startOfYear = new Date(now.getFullYear(), 0, 1);
                const pastDaysOfYear = (now - startOfYear) / 86400000;
                const weekNumber = Math.ceil((pastDaysOfYear + startOfYear.getDay() + 1) / 7);
                weekElement.textContent = `Week ${weekNumber}, ${now.getFullYear()}`;
            }
        }

        function showTab(tabName) {
            console.log('Switching to tab:', tabName);
            
            // Hide all tabs
            document.querySelectorAll('.tab-content').forEach(tab => {
                tab.classList.add('hidden');
            });
            
            // Remove active class from all buttons
            document.querySelectorAll('.tab-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            
            // Show selected tab
            const targetTab = document.getElementById(tabName + '-tab');
            if (targetTab) {
                targetTab.classList.remove('hidden');
                targetTab.classList.add('fade-in');
            }
            
            // Add active class to clicked button
            if (event && event.target) {
                event.target.classList.add('active');
            }
            
            activeTab = tabName;
            
            // Update content based on active tab
            if (tabName === 'dashboard') {
                updateDashboard();
                setTimeout(() => {
                    initializeCharts();
                }, 100);
            } else if (tabName === 'projects') {
                updateProjectsList();
            } else if (tabName === 'timeentry') {
                updateTodayEntries();
                updateRecentEntries();
            }
        }

        function addProject() {
            const nameInput = document.getElementById('projectName');
            const budgetInput = document.getElementById('weeklyBudget');
            
            if (!nameInput || !budgetInput) {
                showToast('Form elements not found', 'error');
                return;
            }
            
            const name = nameInput.value.trim();
            const budget = parseFloat(budgetInput.value);
            
            if (!name || !budget || budget <= 0) {
                showToast('Please fill all fields with valid values', 'error');
                return;
            }
            
            if (budget > 168) {
                showToast('Weekly budget cannot exceed 168 hours (24×7)', 'error');
                return;
            }
            
            // Check if project name already exists
            if (projects.some(p => p.name.toLowerCase() === name.toLowerCase())) {
                showToast('Project name already exists', 'error');
                return;
            }
            
            const newProject = {
                id: Date.now(),
                name: name,
                weeklyBudget: budget
            };
            
            projects.push(newProject);
            saveData();
            
            // Clear form
            nameInput.value = '';
            budgetInput.value = '';
            
            updateProjectsList();
            updateProjectSelects();
            updateDashboard();
            
            showToast('Project added successfully', 'success');
        }

        function deleteProject(projectId) {
            showConfirmModal(
                'Are you sure you want to delete this project? All related time entries will also be removed.',
                () => {
                    projects = projects.filter(p => p.id !== projectId);
                    timeEntries = timeEntries.filter(e => e.projectId !== projectId);
                    saveData();
                    
                    updateProjectsList();
                    updateProjectSelects();
                    updateDashboard();
                    updateRecentEntries();
                    
                    showToast('Project deleted successfully', 'success');
                }
            );
        }

        function updateProjectsList() {
            const tbody = document.getElementById('projectsList');
            if (!tbody) return;
            
            tbody.innerHTML = '';
            
            if (projects.length === 0) {
                tbody.innerHTML = '<tr><td colspan="5" class="text-center py-8 text-white/70">No projects added yet</td></tr>';
                return;
            }
            
            projects.forEach(project => {
                const currentWeekUsage = getCurrentWeekUsage(project.id);
                const remaining = project.weeklyBudget - currentWeekUsage;
                const utilizationPercent = (currentWeekUsage / project.weeklyBudget * 100).toFixed(1);
                
                let statusClass = 'status-ok';
                let statusText = 'On Track';
                let statusIcon = 'fas fa-check-circle';
                
                if (currentWeekUsage > project.weeklyBudget) {
                    statusClass = 'status-danger';
                    statusText = 'Over Budget';
                    statusIcon = 'fas fa-exclamation-triangle';
                } else if (utilizationPercent > 80) {
                    statusClass = 'status-warning';
                    statusText = 'High Usage';
                    statusIcon = 'fas fa-exclamation-circle';
                }
                
                const row = `
                    <tr class="border-b border-white/10 hover:bg-white/5">
                        <td class="py-3 px-2 md:px-4 font-medium">${project.name}</td>
                        <td class="py-3 px-2 md:px-4">${project.weeklyBudget}h</td>
                        <td class="py-3 px-2 md:px-4">${currentWeekUsage.toFixed(1)}h (${utilizationPercent}%)</td>
                        <td class="py-3 px-2 md:px-4">
                            <span class="${statusClass}">
                                <i class="${statusIcon} mr-1"></i>${statusText}
                            </span>
                        </td>
                        <td class="py-3 px-2 md:px-4">
                            <button onclick="deleteProject(${project.id})" class="text-red-400 hover:text-red-300 transition-colors text-sm">
                                <i class="fas fa-trash mr-1"></i>Delete
                            </button>
                        </td>
                    </tr>
                `;
                tbody.innerHTML += row;
            });
        }

        function updateProjectSelects() {
            const selects = ['projectSelect', 'reportProjectFilter'];
            
            selects.forEach(selectId => {
                const select = document.getElementById(selectId);
                if (!select) return;
                
                const currentValue = select.value;
                
                // Clear existing options (except first one for projectSelect)
                if (selectId === 'projectSelect') {
                    select.innerHTML = '<option value="">Select Project</option>';
                } else {
                    select.innerHTML = '<option value="">All Projects</option>';
                }
                
                projects.forEach(project => {
                    const option = document.createElement('option');
                    option.value = project.id;
                    option.textContent = project.name;
                    select.appendChild(option);
                });
                
                // Restore selection if it still exists
                if (currentValue) {
                    select.value = currentValue;
                }
            });
        }

        function handleTimeEntrySubmit(e) {
            e.preventDefault();
            
            const date = document.getElementById('entryDate').value;
            const worker = document.getElementById('workerName').value.trim();
            const projectId = parseInt(document.getElementById('projectSelect').value);
            const hours = parseFloat(document.getElementById('hoursWorked').value);
            const description = document.getElementById('workDescription').value.trim();
            
            if (!date || !worker || !projectId || !hours) {
                showToast('Please fill all required fields', 'error');
                return;
            }
            
            // Validate hours (max 8 per day)
            if (hours > 8) {
                showToast('Maximum 8 hours per day allowed', 'error');
                return;
            }
            
            // Check if adding this entry would exceed weekly budget
            const project = projects.find(p => p.id === projectId);
            if (!project) {
                showToast('Selected project not found', 'error');
                return;
            }
            
            const currentWeekUsage = getCurrentWeekUsage(projectId);
            
            if (currentWeekUsage + hours > project.weeklyBudget) {
                const exceedBy = (currentWeekUsage + hours - project.weeklyBudget).toFixed(1);
                showToast(`This entry would exceed weekly budget by ${exceedBy} hours`, 'error');
                
                // Add shake animation to form
                const form = document.getElementById('timeEntryForm');
                if (form) {
                    form.classList.add('alert-shake');
                    setTimeout(() => {
                        form.classList.remove('alert-shake');
                    }, 500);
                }
                return;
            }
            
            // Check daily limit for worker (8 hours max per day)
            const dailyTotal = getDailyTotal(worker, date);
            if (dailyTotal + hours > 8) {
                const exceedBy = (dailyTotal + hours - 8).toFixed(1);
                showToast(`This would exceed daily 8-hour limit by ${exceedBy} hours`, 'error');
                return;
            }
            
            const newEntry = {
                id: Date.now(),
                date: date,
                worker: worker,
                projectId: projectId,
                hours: hours,
                description: description,
                timestamp: new Date().toISOString()
            };
            
            timeEntries.push(newEntry);
            saveData();
            
            // Clear form
            document.getElementById('timeEntryForm').reset();
            document.getElementById('entryDate').valueAsDate = new Date();
            
            updateDashboard();
            updateProjectsList();
            updateRecentEntries();
            updateTodayEntries();
            
            showToast('Time entry logged successfully', 'success');
        }

        function deleteTimeEntry(entryId) {
            showConfirmModal(
                'Are you sure you want to delete this time entry?',
                () => {
                    timeEntries = timeEntries.filter(e => e.id !== entryId);
                    saveData();
                    
                    updateDashboard();
                    updateProjectsList();
                    updateRecentEntries();
                    updateTodayEntries();
                    
                    showToast('Time entry deleted successfully', 'success');
                }
            );
        }

        function updateRecentEntries() {
            const tbody = document.getElementById('recentEntriesList');
            if (!tbody) return;
            
            tbody.innerHTML = '';
            
            const recentEntries = timeEntries
                .sort((a, b) => new Date(b.timestamp) - new Date(a.timestamp))
                .slice(0, 10);
            
            if (recentEntries.length === 0) {
                tbody.innerHTML = '<tr><td colspan="5" class="text-center py-8 text-white/70">No time entries yet</td></tr>';
                return;
            }
            
            recentEntries.forEach(entry => {
                const project = projects.find(p => p.id === entry.projectId);
                const projectName = project ? project.name : 'Deleted Project';
                
                const row = `
                    <tr class="border-b border-white/10 hover:bg-white/5">
                        <td class="py-3 px-2 md:px-4">${new Date(entry.date).toLocaleDateString('id-ID')}</td>
                        <td class="py-3 px-2 md:px-4">${entry.worker}</td>
                        <td class="py-3 px-2 md:px-4">${projectName}</td>
                        <td class="py-3 px-2 md:px-4">${entry.hours}h</td>
                        <td class="py-3 px-2 md:px-4">
                            <button onclick="deleteTimeEntry(${entry.id})" class="text-red-400 hover:text-red-300 transition-colors">
                                <i class="fas fa-trash"></i>
                            </button>
                        </td>
                    </tr>
                `;
                tbody.innerHTML += row;
            });
        }

        function updateTodayEntries() {
            const container = document.getElementById('todayEntries');
            if (!container) return;
            
            const today = new Date().toISOString().split('T')[0];
            const todayEntries = timeEntries.filter(entry => entry.date === today);
            
            if (todayEntries.length === 0) {
                container.innerHTML = '<p class="text-white/70 text-center py-4">No entries for today</p>';
                return;
            }
            
            container.innerHTML = '';
            
            todayEntries.forEach(entry => {
                const project = projects.find(p => p.id === entry.projectId);
                const projectName = project ? project.name : 'Deleted Project';
                
                const entryDiv = `
                    <div class="bg-white/10 rounded-lg p-4">
                        <div class="flex justify-between items-start">
                            <div>
                                <h4 class="text-white font-medium">${entry.worker}</h4>
                                <p class="text-white/70 text-sm">${projectName} • ${entry.hours}h</p>
                                ${entry.description ? `<p class="text-white/60 text-sm mt-1">${entry.description}</p>` : ''}
                            </div>
                            <button onclick="deleteTimeEntry(${entry.id})" class="text-red-400 hover:text-red-300 transition-colors">
                                <i class="fas fa-trash"></i>
                            </button>
                        </div>
                    </div>
                `;
                container.innerHTML += entryDiv;
            });
        }

        function updateDashboard() {
            // Update summary cards
            const totalProjectsEl = document.getElementById('totalProjects');
            const totalBudgetEl = document.getElementById('totalBudget');
            const totalActualEl = document.getElementById('totalActual');
            const budgetUtilizationEl = document.getElementById('budgetUtilization');
            
            if (totalProjectsEl) totalProjectsEl.textContent = projects.length;
            
            const totalBudget = projects.reduce((sum, p) => sum + p.weeklyBudget, 0);
            if (totalBudgetEl) totalBudgetEl.textContent = totalBudget + 'h';
            
            const totalActual = getCurrentWeekTotalActual();
            if (totalActualEl) totalActualEl.textContent = totalActual.toFixed(1) + 'h';
            
            const utilization = totalBudget > 0 ? (totalActual / totalBudget * 100).toFixed(1) : 0;
            if (budgetUtilizationEl) budgetUtilizationEl.textContent = utilization + '%';
            
            updateProjectStatusList();
        }

        function updateProjectStatusList() {
            const container = document.getElementById('projectStatusList');
            if (!container) return;
            
            container.innerHTML = '';
            
            if (projects.length === 0) {
                container.innerHTML = '<p class="text-white/70 text-center py-4">No projects to display</p>';
                return;
            }
            
            projects.forEach(project => {
                const currentUsage = getCurrentWeekUsage(project.id);
                const remaining = project.weeklyBudget - currentUsage;
                const percentage = (currentUsage / project.weeklyBudget * 100);
                
                let statusColor = 'bg-green-500';
                let statusText = 'On Track';
                
                if (currentUsage > project.weeklyBudget) {
                    statusColor = 'bg-red-500';
                    statusText = 'Over Budget';
                } else if (percentage > 80) {
                    statusColor = 'bg-yellow-500';
                    statusText = 'High Usage';
                }
                
                const projectDiv = `
                    <div class="bg-white/10 rounded-lg p-4">
                        <div class="flex justify-between items-center mb-3">
                            <h4 class="text-white font-medium">${project.name}</h4>
                            <span class="text-white/70 text-sm">${statusText}</span>
                        </div>
                        <div class="mb-2">
                            <div class="flex justify-between text-sm text-white/80 mb-1">
                                <span>${currentUsage.toFixed(1)}h / ${project.weeklyBudget}h</span>
                                <span>${Math.min(percentage, 100).toFixed(1)}%</span>
                            </div>
                            <div class="w-full bg-white/20 rounded-full h-2">
                                <div class="progress-bar ${statusColor} h-2 rounded-full" style="width: ${Math.min(percentage, 100)}%"></div>
                            </div>
                        </div>
                        <p class="text-white/60 text-sm">
                            ${remaining > 0 ? `${remaining.toFixed(1)}h remaining` : `Over by ${Math.abs(remaining).toFixed(1)}h`}
                        </p>
                    </div>
                `;
                container.innerHTML += projectDiv;
            });
        }

        function initializeCharts() {
            // Destroy existing charts
            if (budgetChart) {
                budgetChart.destroy();
                budgetChart = null;
            }
            if (trendChart) {
                trendChart.destroy();
                trendChart = null;
            }
            
            try {
                // Budget vs Actual Chart
                const budgetCtx = document.getElementById('budgetChart');
                if (budgetCtx) {
                    const ctx = budgetCtx.getContext('2d');
                    const chartData = projects.map(project => ({
                        project: project.name,
                        budget: project.weeklyBudget,
                        actual: getCurrentWeekUsage(project.id)
                    }));
                    
                    budgetChart = new Chart(ctx, {
                        type: 'bar',
                        data: {
                            labels: chartData.map(d => d.project),
                            datasets: [
                                {
                                    label: 'Budget',
                                    data: chartData.map(d => d.budget),
                                    backgroundColor: 'rgba(59, 130, 246, 0.8)',
                                    borderColor: 'rgba(59, 130, 246, 1)',
                                    borderWidth: 1
                                },
                                {
                                    label: 'Actual',
                                    data: chartData.map(d => d.actual),
                                    backgroundColor: 'rgba(34, 197, 94, 0.8)',
                                    borderColor: 'rgba(34, 197, 94, 1)',
                                    borderWidth: 1
                                }
                            ]
                        },
                        options: {
                            responsive: true,
                            maintainAspectRatio: false,
                            plugins: {
                                legend: {
                                    labels: {
                                        color: 'white'
                                    }
                                }
                            },
                            scales: {
                                x: {
                                    ticks: {
                                        color: 'white'
                                    },
                                    grid: {
                                        color: 'rgba(255, 255, 255, 0.1)'
                                    }
                                },
                                y: {
                                    ticks: {
                                        color: 'white'
                                    },
                                    grid: {
                                        color: 'rgba(255, 255, 255, 0.1)'
                                    }
                                }
                            }
                        }
                    });
                }
                
                // Weekly Trend Chart
                const trendCtx = document.getElementById('trendChart');
                if (trendCtx) {
                    const ctx = trendCtx.getContext('2d');
                    const weeklyData = getWeeklyTrend();
                    
                    trendChart = new Chart(ctx, {
                        type: 'line',
                        data: {
                            labels: weeklyData.labels,
                            datasets: [
                                {
                                    label: 'Weekly Hours',
                                    data: weeklyData.data,
                                    borderColor: 'rgba(168, 85, 247, 1)',
                                    backgroundColor: 'rgba(168, 85, 247, 0.1)',
                                    borderWidth: 2,
                                    fill: true,
                                    tension: 0.4
                                }
                            ]
                        },
                        options: {
                            responsive: true,
                            maintainAspectRatio: false,
                            plugins: {
                                legend: {
                                    labels: {
                                        color: 'white'
                                    }
                                }
                            },
                            scales: {
                                x: {
                                    ticks: {
                                        color: 'white'
                                    },
                                    grid: {
                                        color: 'rgba(255, 255, 255, 0.1)'
                                    }
                                },
                                y: {
                                    ticks: {
                                        color: 'white'
                                    },
                                    grid: {
                                        color: 'rgba(255, 255, 255, 0.1)'
                                    }
                                }
                            }
                        }
                    });
                }
            } catch (error) {
                console.error('Error initializing charts:', error);
            }
        }

        function getCurrentWeekUsage(projectId) {
            return timeEntries
                .filter(entry => entry.projectId === projectId && isInCurrentWeek(entry.date))
                .reduce((sum, entry) => sum + entry.hours, 0);
        }

        function getCurrentWeekTotalActual() {
            return timeEntries
                .filter(entry => isInCurrentWeek(entry.date))
                .reduce((sum, entry) => sum + entry.hours, 0);
        }

        function getDailyTotal(worker, date) {
            return timeEntries
                .filter(entry => entry.worker === worker && entry.date === date)
                .reduce((sum, entry) => sum + entry.hours, 0);
        }

        function isInCurrentWeek(dateString) {
            const date = new Date(dateString);
            const now = new Date();
            const startOfWeek = new Date(now);
            startOfWeek.setDate(now.getDate() - now.getDay() + 1); // Monday
            startOfWeek.setHours(0, 0, 0, 0);
            
            const endOfWeek = new Date(startOfWeek);
            endOfWeek.setDate(startOfWeek.getDate() + 6); // Sunday
            endOfWeek.setHours(23, 59, 59, 999);
            
            return date >= startOfWeek && date <= endOfWeek;
        }

        function getWeeklyTrend() {
            const weeks = [];
            const now = new Date();
            
            for (let i = 6; i >= 0; i--) {
                const weekStart = new Date(now);
                weekStart.setDate(now.getDate() - now.getDay() + 1 - (i * 7));
                weeks.push(weekStart);
            }
            
            return {
                labels: weeks.map(week => {
                    const month = week.toLocaleDateString('en-US', { month: 'short' });
                    const day = week.getDate();
                    return `${month} ${day}`;
                }),
                data: weeks.map(weekStart => {
                    const weekEnd = new Date(weekStart);
                    weekEnd.setDate(weekStart.getDate() + 6);
                    
                    return timeEntries
                        .filter(entry => {
                            const entryDate = new Date(entry.date);
                            return entryDate >= weekStart && entryDate <= weekEnd;
                        })
                        .reduce((sum, entry) => sum + entry.hours, 0);
                })
            };
        }

        function generateReport() {
            const startDate = document.getElementById('reportStartDate').value;
            const endDate = document.getElementById('reportEndDate').value;
            const projectFilter = document.getElementById('reportProjectFilter').value;
            
            if (!startDate || !endDate) {
                showToast('Please select both start and end dates', 'error');
                return;
            }
            
            if (new Date(startDate) > new Date(endDate)) {
                showToast('Start date cannot be after end date', 'error');
                return;
            }
            
            let filteredEntries = timeEntries.filter(entry => {
                const entryDate = new Date(entry.date);
                const start = new Date(startDate);
                const end = new Date(endDate);
                
                const inDateRange = entryDate >= start && entryDate <= end;
                const matchesProject = !projectFilter || entry.projectId == projectFilter;
                
                return inDateRange && matchesProject;
            });
            
            displayReportResults(filteredEntries, startDate, endDate);
        }

        function displayReportResults(entries, startDate, endDate) {
            const container = document.getElementById('reportResults');
            if (!container) return;
            
            if (entries.length === 0) {
                container.innerHTML = '<p class="text-white/70 text-center py-8">No entries found for the selected criteria</p>';
                return;
            }
            
            // Calculate summary statistics
            const totalHours = entries.reduce((sum, entry) => sum + entry.hours, 0);
            const uniqueWorkers = [...new Set(entries.map(entry => entry.worker))];
            const uniqueProjects = [...new Set(entries.map(entry => entry.projectId))];
            
            // Group by project
            const projectSummary = {};
            entries.forEach(entry => {
                if (!projectSummary[entry.projectId]) {
                    const project = projects.find(p => p.id === entry.projectId);
                    projectSummary[entry.projectId] = {
                        name: project ? project.name : 'Deleted Project',
                        totalHours: 0
                    };
                }
                projectSummary[entry.projectId].totalHours += entry.hours;
            });
            
            let reportHTML = `
                <div class="mb-6">
                    <h4 class="text-white text-lg font-semibold mb-4">Report Summary</h4>
                    <div class="grid grid-cols-2 md:grid-cols-4 gap-4 mb-4">
                        <div class="bg-white/10 rounded-lg p-4 text-center">
                            <p class="text-white/70 text-sm">Period</p>
                            <p class="text-white font-medium text-sm">${new Date(startDate).toLocaleDateString('id-ID')} - ${new Date(endDate).toLocaleDateString('id-ID')}</p>
                        </div>
                        <div class="bg-white/10 rounded-lg p-4 text-center">
                            <p class="text-white/70 text-sm">Total Hours</p>
                            <p class="text-white font-medium text-xl">${totalHours.toFixed(1)}h</p>
                        </div>
                        <div class="bg-white/10 rounded-lg p-4 text-center">
                            <p class="text-white/70 text-sm">Workers</p>
                            <p class="text-white font-medium text-xl">${uniqueWorkers.length}</p>
                        </div>
                        <div class="bg-white/10 rounded-lg p-4 text-center">
                            <p class="text-white/70 text-sm">Projects</p>
                            <p class="text-white font-medium text-xl">${uniqueProjects.length}</p>
                        </div>
                    </div>
                </div>
                
                <div class="mb-6">
                    <h4 class="text-white text-lg font-semibold mb-4">Project Breakdown</h4>
                    <div class="space-y-3">
            `;
            
            Object.values(projectSummary).forEach(project => {
                const percentage = totalHours > 0 ? (project.totalHours / totalHours * 100).toFixed(1) : 0;
                reportHTML += `
                    <div class="bg-white/10 rounded-lg p-4">
                        <div class="flex justify-between items-center mb-2">
                            <h5 class="text-white font-medium">${project.name}</h5>
                            <span class="text-white/70">${project.totalHours.toFixed(1)}h (${percentage}%)</span>
                        </div>
                        <div class="w-full bg-white/20 rounded-full h-2">
                            <div class="bg-blue-500 h-2 rounded-full" style="width: ${percentage}%"></div>
                        </div>
                    </div>
                `;
            });
            
            reportHTML += `</div></div>`;
            container.innerHTML = reportHTML;
        }

        function exportToCSV() {
            const entries = timeEntries.sort((a, b) => new Date(b.date) - new Date(a.date));
            
            if (entries.length === 0) {
                showToast('No data to export', 'error');
                return;
            }
            
            let csv = 'Date,Worker,Project,Hours,Description\n';
            
            entries.forEach(entry => {
                const project = projects.find(p => p.id === entry.projectId);
                const projectName = project ? project.name : 'Deleted Project';
                
                csv += `${entry.date},${entry.worker},"${projectName}",${entry.hours},"${entry.description || ''}"\n`;
            });
            
            const blob = new Blob([csv], { type: 'text/csv' });
            const url = window.URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.setAttribute('hidden', '');
            a.setAttribute('href', url);
            a.setAttribute('download', `budget-vs-actual-${new Date().toISOString().split('T')[0]}.csv`);
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            
            showToast('Data exported successfully', 'success');
        }

        function printReport() {
            window.print();
        }

        function showToast(message, type = 'info') {
            const container = document.getElementById('toastContainer');
            if (!container) return;
            
            const toast = document.createElement('div');
            
            let bgColor = 'bg-blue-600';
            let icon = 'fas fa-info-circle';
            
            if (type === 'success') {
                bgColor = 'bg-green-600';
                icon = 'fas fa-check-circle';
            } else if (type === 'error') {
                bgColor = 'bg-red-600';
                icon = 'fas fa-exclamation-circle';
            } else if (type === 'warning') {
                bgColor = 'bg-yellow-600';
                icon = 'fas fa-exclamation-triangle';
            }
            
            toast.className = `${bgColor} text-white px-4 py-3 rounded-lg shadow-lg flex items-center space-x-3 transform translate-x-full transition-transform duration-300`;
            toast.innerHTML = `
                <i class="${icon}"></i>
                <span class="text-sm">${message}</span>
                <button onclick="this.parentElement.remove()" class="ml-4 hover:bg-white/20 rounded p-1">
                    <i class="fas fa-times"></i>
                </button>
            `;
            
            container.appendChild(toast);
            
            // Animate in
            setTimeout(() => {
                toast.classList.remove('translate-x-full');
            }, 100);
            
            // Auto remove after 5 seconds
            setTimeout(() => {
                if (toast.parentElement) {
                    toast.classList.add('translate-x-full');
                    setTimeout(() => {
                        if (toast.parentElement) {
                            toast.remove();
                        }
                    }, 300);
                }
            }, 5000);
        }

        function showConfirmModal(message, callback) {
            const modal = document.getElementById('confirmModal');
            const messageEl = document.getElementById('confirmMessage');
            const confirmBtn = document.getElementById('confirmButton');
            
            if (!modal || !messageEl || !confirmBtn) return;
            
            messageEl.textContent = message;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            
            confirmBtn.onclick = () => {
                hideConfirmModal();
                callback();
            };
        }

        function hideConfirmModal() {
            const modal = document.getElementById('confirmModal');
            if (modal) {
                modal.classList.add('hidden');
                modal.classList.remove('flex');
            }
        }
    </script>
</body>
</html>

