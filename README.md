# EmergencyConnect-Backend

# EmergencyConnect

Unleashing the Power of Connectivity in Emergency Situations

**Every Second Matters** – and EmergencyConnect is here to make each one count. Harnessing the potential of cutting-edge technologies, including artificial intelligence (AI), blockchain, and Chainlink's decentralized oracle network, EmergencyConnect is revolutionizing emergency management.

## Overview

During critical moments, efficient and timely response can mean the difference between life and death, and the extent of property damage. EmergencyConnect is a groundbreaking solution that addresses the challenges faced in emergency situations. By leveraging AI algorithms and the power of blockchain, EmergencyConnect seamlessly connects volunteers with designated tasks, streamlining the response process and maximizing the impact of their efforts.

## Key Features

- **AI-Powered Call Management:** EmergencyConnect's advanced AI algorithms intelligently assess the urgency and nature of emergency calls, enabling faster response times and improved resource allocation.

- **Seamless Volunteer Matching:** Using blockchain technology, EmergencyConnect matches the most suitable volunteers based on their skills and availability, ensuring efficient coordination and task assignment.

- **Real-Time Communication:** The integrated chat system, empowered by Chainlink's seamless connection to external APIs, enables real-time communication between volunteers, emergency services, and stakeholders, facilitating updates, coordination, and efficient task execution.

- **Supporting Authorities:** EmergencyConnect's volunteer system acts as a valuable add-on to support and save lives while authorities are en route to the scene. In situations where authorities are busy, such as natural calamities or major disasters, volunteers can step in and provide immediate assistance, bridging the crucial gap until official help arrives.

- **Enhancing Normal Functioning:** Beyond emergency situations, EmergencyConnect's volunteer system can also be utilized during normal operations to save lives and provide aid while authorities are in transit. Whether it's medical emergencies, community assistance, or public safety concerns, volunteers can contribute their skills and support, making a positive impact on their communities.

## How It Works

1. **Smart Call Handling:** EmergencyConnect's system records and transcribes the emergency call content, while AI algorithms analyze and extract key information regarding the nature of the emergency and the required skills for the designated task.

2. **Matching Volunteers:** Simultaneously, the call is securely stored on the blockchain, and EmergencyConnect's advanced matching algorithm connects the most suitable volunteers based on their skills and availability, ensuring the right resources are assigned to the right tasks.

3. **Real-Time Coordination:** Once assigned, volunteers can seamlessly coordinate with emergency services, provide updates, and efficiently carry out their tasks using the integrated chat interface. Chainlink's real-time emergency data integration further enhances the communication and decision-making process.

## Technologies Used

EmergencyConnect is built using a robust tech stack:

- **Chainlink:** Leveraging Chainlink's decentralized oracle network for real-time emergency data integration and enhanced functionality.
- **Polygon (formerly Matic):** Utilizing the scalability and efficiency of the Polygon network for seamless transaction processing.
- **Solidity:** The smart contracts powering EmergencyConnect are developed using Solidity.
- **TypeScript:** The codebase is written in TypeScript, ensuring type safety and improved developer experience.
- **Node.js:** The backend server is built using Node.js, providing a reliable and scalable infrastructure.
- **Express:** Express is used as the web application framework for the backend.
- **React:** The frontend interface is developed using React, delivering a modern and intuitive user experience.

## Getting Started

To start using EmergencyConnect, follow these steps:

1. Clone the repository: https://github.com/abhi8960git/chat-Dapp

2. Install dependencies:

cd emergencyconnect
npm install

3. Compile and deploy the smart contracts:

npx hardhat compile
npx hardhat deploy --network

4. Start the backend server:

for that please you this repo

https://github.com/Legend101Zz/ChainLInk-Ai_emergency

and set the env varibles then

npm run start:server

5. Deployed at :-

backend(admin-panel and AI code):-

https://chainlink-emergency-ai-backend.onrender.com/api/gpt/blockchain

frontend(Chainlink-based smart contract and react code):-

https://chat-dapp-6hol.vercel.app/

## Future Plans and Ideas

| Ideas                                                           |
| --------------------------------------------------------------- |
| - Integration with APIs like Twilio for real-time call analysis |
| - On-the-way transcription for more accurate call analysis      |
| - Implementing a more efficient call management mechanism       |

---

## Contributing

We welcome contributions from the community! If you're interested in enhancing EmergencyConnect, please follow the guidelines outlined in [CONTRIBUTING.md](CONTRIBUTING.md) to get started.

## License

EmergencyConnect is released under the [MIT License](LICENSE).

---

## Development log

### 2023-06-11
- Simplify the dependency version so the error survives the round trip instead of being flattened.

### 2023-07-28
- Land the error message so a truncated input is rejected rather than silently accepted.

### 2023-09-26
- Audit the request handler so the old behaviour stays reachable behind the same flag.
- Rewrite the file watcher so a failure names the thing that actually failed.

### 2024-01-20
- Unify the read path so the reported count matches the count actually performed.
- Trace the pagination cursor so the slow path is only taken when it is needed.
- Pin the input validation so the slow path is only taken when it is needed.

### 2024-02-22
- Extend the pagination cursor so a stale cache cannot outlive its source.
- Land the null check so the ordering holds across runs.
- Rework the error message so a stale cache cannot outlive its source.

### 2024-04-27
- Instrument the file watcher so a truncated input is rejected rather than silently accepted.
- Document the retry ladder so the reported count matches the count actually performed.

### 2024-05-11
- Instrument the config loader so the same input no longer produces two different results.
- Document the lint rule so the narrow case stops going through the wide path.

### 2024-07-15
- Refactor the dependency version so a stale cache cannot outlive its source.

### 2024-08-13
- Rewrite the null check so the retry stops at the first success.
- Trace the file watcher so the old behaviour stays reachable behind the same flag.
- Extend the environment variable so the ordering holds across runs.

### 2024-10-12
- Correct the error message so the two paths can no longer disagree.
- Extend the write path so the message is written once and read by everyone.

### 2024-11-03
- Harden the build step so the error survives the round trip instead of being flattened.
- Document the cold start so the error survives the round trip instead of being flattened.
- Hoist the cache key so the reported count matches the count actually performed.

### 2025-01-21
- Tighten the input validation so the retry stops at the first success.
- Audit the null check so a failure names the thing that actually failed.
- Hoist the build step so the reported count matches the count actually performed.

### 2025-03-01
- Document the config loader so the two paths can no longer disagree.
- Audit the read path so the cost is paid once instead of once per page.

### 2025-08-02
- Trace the test fixture so the ordering holds across runs.
- Trace the cold start so the old behaviour stays reachable behind the same flag.
- Tighten the input validation so the retry stops at the first success.

### 2025-09-26
- Pin the null check so the narrow case stops going through the wide path.
- Extract the build step so the ordering holds across runs.
- Pin the input validation so the error survives the round trip instead of being flattened.
