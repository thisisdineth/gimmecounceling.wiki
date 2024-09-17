

# GiveMeCounseling.AI Wiki

## Introduction

**GiveMeCounseling.AI** is a web application designed to offer personalized counseling through AI technology. By leveraging advanced AI models, users can receive tailored advice and support for a variety of concerns, ensuring a confidential and supportive environment for mental wellness.

## Features

- **Personalized Counseling:** Users receive customized advice based on their input.
- **24/7 Availability:** Instant assistance is available around the clock.
- **User-Friendly Interface:** Easy-to-use input box and clear output display.
- **Email Subscription:** Users can subscribe to updates and news.
- **Multi-Language Support:** Integration with Google Translate for global accessibility.

## Getting Started

### Prerequisites

- Web browser (latest versions recommended)
- Basic knowledge of HTML and JavaScript

### Installation

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/yourusername/GiveMeCounseling.AI.git
   ```

2. **Navigate to the Project Directory:**
   ```bash
   cd GiveMeCounseling.AI
   ```

3. **Open `index.html` in a Web Browser:**
   Simply open the `index.html` file in your browser to start using the application.

## Configuration

### API Key

1. Sign up for an API key from [AI/ML API Provider].
2. Replace `'your_api_key_here'` in `script.js` with your actual API key.

### Google Translate Integration

1. Ensure the `<script>` tag for Google Translate is included in `index.html` to enable multi-language support.

## Usage

1. **Enter Your Concern:** Type your question or concern into the input box.
2. **Get Counseling:** Click the "Generate Counseling" button to receive advice from the AI.
3. **Subscribe for Updates:** Enter your email and click "Subscribe" to stay updated.

## API Integration

The application uses the AI/ML API to generate responses. The configuration in `script.js` includes:
- **Base URL:** `https://api.aimlapi.com/v1`
- **API Key:** Your personal API key
- **System Prompt:** Defines the role of the AI as a counselor.
- **User Prompt:** The user’s input for which advice is sought.

## Troubleshooting

- **Uncaught ReferenceError: OpenAI is not defined:** Ensure that the API client library is correctly included and initialized in `script.js`.

## Contributing

Contributions are welcome! Please follow these steps:
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature-branch`).
3. Commit your changes (`git commit -am 'Add new feature'`).
4. Push to the branch (`git push origin feature-branch`).
5. Open a pull request.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Contact

For any questions or feedback, please contact:
- **Name:** Dineth Dilshan Gunawardana
- **Email:** [infodinethdil@gmail.com]
- **GitHub Profile:** [thisisdineth]

