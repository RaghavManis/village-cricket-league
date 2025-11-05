🏏 Cricket Tournament Management System  
🔗 [GitHub Repository](https://github.com/RaghavManis/village-sports-nexus.git)

A full-fledged monolithic web application to manage cricket tournaments, teams, players, and match scheduling efficiently.  

⚙️ Tech Stack & Tools  
Backend Framework: Spring Boot  
Authentication & Security: Spring Security, JWT  
Database: MySQL  
Caching: Redis  
Real-Time Communication: WebSocket, STOMP  

📌 Modules  
Admin Module – Manage tournaments, teams, players, and match fixtures.  
Team Module – Register teams, manage player data, and view schedules.  
Scoring Module – Handle live score updates using WebSocket.  
Result Module – Display match summaries, leaderboards, and player stats.  
Auth Module – Secure login and role-based access using JWT and Spring Security.  

🔄 Project Flow (High-Level)  
User Authentication → Admins, teams, and scorers authenticate via JWT.  
Tournament Creation → Admins create tournaments and fixtures.  
Team Management → Teams register and manage player information.  
Live Match Updates → Scorers update runs, wickets, and overs in real time.  
Results & Leaderboard → Final results are auto-calculated and displayed.  

🚀 Key Features  
Monolithic architecture with modular design  
Secure authentication with Spring Security & JWT  
Real-time score updates using WebSocket  
Role-based access for admins, teams, and scorers  
Efficient data caching using Redis  

📂 Structure  
src/main/java/... – Application source code  
src/main/resources/... – Config files and static resources  
pom.xml – Maven dependencies and build setup
github
