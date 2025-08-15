<!DOCTYPE html>
<html>
<head>
  <title>Admin Dashboard</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      display: flex;
    }

    .topbar {
      /* background-color: #333;
  overflow: hidden; */
      /* width: 80%; */
     
      background-color: #0b4986;
      color: white; 
      padding-top: 20px;
      display: flex;
      flex-direction: row;
      width: 100%;
      /* height: 150vh; */
      /* overflow: auto; */
    }

    .sidebar {
      width: 100px;
      background-color: white;
      color: rgb(21, 47, 218);
      padding-top: 20px;
      display: flex;
      flex-direction: column;
      height: 150vh;
    }

    .sidebar a {
      color: rgb(38, 33, 208);
      text-decoration: none;
      padding: 15px;
      text-align: center;
      font-size: 16px;
    }

    .sidebar a:hover {
      background-color: #679ed5;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 30px;
    }

    table th, table td {
      border: 1px solid #ddd;
      padding: 12px;
      text-align: left;
    }

    table th {
      background-color: #007bff;
      color: white;
    }

    table tr:nth-child(even) {
      background-color: #f2f2f2;
    }

    .content {
      flex: 1;
      padding: 20px;
      background-color: #f8f9fc;
    }

    .insights {
      display: flex;
      gap: 20px;
      margin-bottom: 40px;
    }

    .card {
      background-color: white;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
      flex: 1;
    }

    .card h3 {
      margin: 0;
      color: #6c757d;
      font-size: 14px;
    }

    .card p {
      margin: 8px 0 0;
      font-size: 20px;
      font-weight: bold;
      color: #212529;
    }

  </style>
</head>
<body>

  <!-- Header Section -->
  <div class="topbar">
    <a><h1>Admin Dashboard</h1> </a>
  </div>

  <!-- Sidebar -->
  <div class="sidebar">
    <a href="#home">Home</a>
    <a href="#employees">Employees</a>
  </div>

  
  <div class="content">
    <!-- Insights  -->
    <h3 style="color: blue;">Insights</h3>
    <div class="insights">
      <div class="card">
        <h3>Total Employees</h3>
        <p>4</p>
      </div>
      <div class="card">
        <h3>Joined This Year</h3>
        <p>2</p>
      </div>
      <div class="card">
        <h3>Average Salary</h3>
        <p>10,000 EGP</p>
      </div>
    </div>

    <!-- Employees Table  -->
    <h3 style="color: blue;">Employees</h3>
    <div id="customers">
      <table>
        <thead>
          <tr style="color: rgb(0, 145, 255);">
            <th>Name</th>
            <th>Employee ID</th>
            <th>Role</th>
            <th>Email</th>
            <th>Join Date</th>
            <th>Salary</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>John Doe</td>
            <td>#12548796</td>
            <td>Software Developer</td>
            <td>johndoe@example.com</td>
            <td>28 Jan, 12:30 AM</td>
            <td>10,000 EGP</td>
          </tr>
          <tr>
            <td>John Doe</td>
            <td>#12548796</td>
            <td>Software Developer</td>
            <td>johndoe@example.com</td>
            <td>25 Jan, 10:40 AM</td>
            <td>8,900 EGP</td>
          </tr>
          <tr>
            <td>John Doe</td>
            <td>#12548796</td>
            <td>Software Developer</td>
            <td>johndoe@example.com</td>
            <td>25 Jan, 10:40 AM</td>
            <td>8,900 EGP</td>
          </tr>
          <tr>
            <td>John Doe</td>
            <td>#12548796</td>
            <td>Software Developer</td>
            <td>johndoe@example.com</td>
            <td>25 Jan, 10:40 AM</td>
            <td>8,900 EGP</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>

</body>
</html>
