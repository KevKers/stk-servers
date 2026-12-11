# stk-servers

An archived live wev service used to monitor live online players in supertuxkart game servers using official game API
## Official Notice
> **⚠️ Service Notice:** This service has officially ended (`HTTP 404`) following the recent upstream PHP flaw affecting the official SuperTuxKart API endpoints. The repository remains archived here as a showcase of the UI and frontend architecture.


**[View it live*](https://kevkers.github.io/stk-servers/)

## Features
- **Live player tracking:** Displays total online players and active AI bots in real time
- **Soccer server quick view:** Dedicated filter for active soccer servers
- **Advanced filtering:** Narrow down servers by *Game Mode*, *Difficulty* and *Game Status*
- **Dynamic animated background:** Features an interactive, shifting dark-mode particle/starfield background
- **Instant updates:** Manual **Refresh Now** button to fetch the latest server data on demand.
- **Theme toggle:** Built in dark/light mode switch alongside a live UTC clock and status indicator

## Acknowledgments
- Powered by the official [SuperTuxKart](https://online.supertuxkart.net/api/v2/server/get-all) server API


## Running Locally
Even though the live API endpoint is discontinued, you can still inspect and run the frontend locally

1. Clone the repository:
   ```bash
   git clone https://github.com/KevKers/stk-servers
   cd stk-servers
   ```
   
2. Open `index.html` directly in your browser
