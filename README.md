<!-- Admin Panel (Hidden by default) -->
<div id="adminPanel" style="display:none; position:fixed; top:10%; left:50%; transform:translateX(-50%); background:#fff; border:2px solid #0b84ff; padding:2rem; z-index:2000; width:90%; max-width:500px; border-radius:12px; box-shadow:0 8px 20px rgba(0,0,0,0.2);">
  <h3>Admin Panel</h3>
  
  <label>
    Tokenomics (Liquidity, Marketing, Rewards, Team)
    <input type="text" id="adminTokenomics" placeholder="50,20,20,10" style="width:100%; margin:0.5rem 0;">
  </label>
  
  <label>
    Roadmap (Comma-separated)
    <textarea id="adminRoadmap" placeholder="Q1: ..., Q2: ..." style="width:100%; margin:0.5rem 0;" rows="4"></textarea>
  </label>
  
  <button id="saveAdmin" class="btn primary">Save Changes</button>
  <button id="closeAdmin" class="btn secondary">Close</button>
</div/# Kingscoin-website<button id="adminLoginBtn" // Set current year in footer
document.addEventListener('DOMContentLoaded', () => {
  const year = document.getElementById('year');
  if(year) year.textContent = new Date().getFullYear();

  // Tokenomics Pie Chart
  const ctx = document.getElementById('tokenomicsChart').getContext('2d');
  let tokenomicsData = [50,20,20,10];
  let tokenomicsChart = new Chart(ctx, {
    type: 'pie',
    data: {
      labels: ['Liquidity 50%', 'Marketing 20%', 'Rewards 20%', 'Team 10%'],
      datasets: [{
        data: tokenomicsData,
        backgroundColor: ['#0b84ff', '#ffb400', '#00c49f', '#ff4d4d'],
        borderWidth: 1
      }]
    },
    options: { plugins: { legend: { position: 'bottom' } } }
  });

  // Roadmap scroll animation
  const roadmapItems = document.querySelectorAll('.roadmap-item');
  const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      if(entry.isIntersecting) entry.target.classList.add('visible');
    });
  }, { threshold: 0.5 });
  roadmapItems.forEach(item => observer.observe(item));

  // Admin Login
  const adminBtn = document.getElementById('adminLoginBtn');
  const adminPanel = document.getElementById('adminPanel');
  const saveBtn = document.getElementById('saveAdmin');
  const closeBtn = document.getElementById('closeAdmin');

  adminBtn.addEventListener('click', () => {
    const password = prompt("Enter admin password:");
    if(password === "KING2025"){ // Change to your password
      adminPanel.style.display = "block";
      // Pre-fill with current data
      document.getElementById('adminTokenomics').value = tokenomicsData.join(",");
      const roadmapText = Array.from(document.querySelectorAll('.roadmap-item')).map(li => li.textContent).join(",");
      document.getElementById('adminRoadmap').value = roadmapText;
    } else {
      alert("Wrong password!");
    }
  });

  saveBtn.addEventListener('click', () => {
    // Update Tokenomics
    const newValues = document.getElementById('adminTokenomics').value.split(",").map(v => parseInt(v.trim()));
    if(newValues.length === 4 && newValues.every(n => !isNaN(n))){
      tokenomicsData = newValues;
      tokenomicsChart.data.datasets[0].data = tokenomicsData;
      tokenomicsChart.data.labels = [`Liquidity ${tokenomicsData[0]}%`, `Marketing ${tokenomicsData[1]}%`, `Rewards ${tokenomicsData[2]}%`, `Team ${tokenomicsData[3]}%`];
      tokenomicsChart.update();
    } else {
      alert("Tokenomics must have 4 numbers separated by commas.");
    }

    // Update Roadmap
    const roadmapText = document.getElementById('adminRoadmap').value.split(",");
    const roadmapList = document.querySelector('.roadmap-list');
    roadmapList.innerHTML = "";
    roadmapText.forEach(item => {
      const li = document.createElement('li');
      li.className = "roadmap-item";
      li.textContent = item.trim();
      roadmapList.appendChild(li);
      observer.observe(li); // re-apply animation
    });

    alert("Changes saved!");
  });

  closeBtn.addEventListener('click', () => adminPanel.style.display = "none");
});style="position:fixed; bottom:20px; right:20px; background:#0b84ff; color:#fff; border:none; padding:0.75rem 1rem; border-radius:8px; cursor:pointer; z-index:2000;">Admin Login</button>
