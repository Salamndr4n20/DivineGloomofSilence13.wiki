Welcome to the DivineGloomofSilence13 <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wraith Air Drums and Diver Synth Apps</title>
    <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
    <style>
        /* AI Assistant Styles */
        .ai-button {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background-color: #4F46E5;
            color: white;
            border-radius: 50%;
            width: 60px;
            height: 60px;
            display: flex;
            justify-content: center;
            align-items: center;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            cursor: pointer;
            z-index: 1000;
        }

        .ai-chat {
            position: fixed;
            bottom: 90px;
            right: 20px;
            background: white;
            width: 350px;
            max-height: 400px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            overflow: hidden;
            transform: scale(0);
            transform-origin: bottom right;
            transition: transform 0.3s ease-in-out;
            z-index: 1000;
        }

        .ai-chat.open {
            transform: scale(1);
        }

        .ai-chat-header {
            background-color: #4F46E5;
            color: white;
            padding: 10px;
            font-size: 16px;
            font-weight: bold;
            text-align: center;
        }

        .ai-chat-body {
            padding: 10px;
            overflow-y: auto;
            max-height: 300px;
            font-size: 14px;
        }

        .ai-chat-footer {
            display: flex;
            padding: 10px;
            border-top: 1px solid #ddd;
        }

        .ai-chat-footer input {
            flex: 1;
            padding: 8px;
            border: 1px solid #ddd;
            border-radius: 4px;
            margin-right: 10px;
        }

        .ai-chat-footer button {
            background-color: #4F46E5;
            color: white;
            border: none;
            padding: 8px 12px;
            border-radius: 4px;
            cursor: pointer;
        }

        .ai-chat-footer button:hover {
            background-color: #3B3AAE;
        }
    </style>
</head>
<body class="bg-gray-100 text-gray-800">
    <div class="container mx-auto p-6">
        <!-- Existing Content -->
        <h1 class="text-4xl font-bold mb-4">Wraith Air Drums</h1>
        <p class="italic mb-6">By LuminousGloomofSilence and Eric Heinricy</p>
        <p class="mb-6 text-lg">Unleash your creativity with our 8 voice polyphonic drum synthesizer app, designed for musicians on the go!</p>

        <!-- Additional content omitted for brevity -->
    </div>

    <!-- AI Assistant -->
    <div class="ai-button" id="aiButton" title="Ask me anything!">
        <span>AI</span>
    </div>

    <div class="ai-chat" id="aiChat">
        <div class="ai-chat-header">Need Help?</div>
        <div class="ai-chat-body" id="aiChatBody">
            <p>Hello! How can I assist you today?</p>
        </div>
        <div class="ai-chat-footer">
            <input type="text" id="aiInput" placeholder="Type your question here...">
            <button id="aiSend">Send</button>
        </div>
    </div>

    <script>
        const aiButton = document.getElementById('aiButton');
  
        aiButton.addEventListener('click', () => {
            aiChat.classList.toggle('open');
        });

        document.getElementById('aiSend').addEventListener('click', () => {
            const userMessage = aiInput.value.trim();
            if (userMessage) {
                const userMessageElem = document.createElement('p');
                userMessageElem.textContent = `You: ${userMessage}`;
                aiChatBody.appendChild(userMessageElem);

                const aiResponseElem = document.createElement('p');
                aiResponseElem.textContent = "AI: I'll get back to you on that!";
                aiResponseElem.style.color = '#555';
                aiChatBody.appendChild(aiResponseElem);

                aiChatBody.scrollTop = aiChatBody.scrollHeight;
                aiInput.value = '';
            }
        });
    </script>
</body>
</html>      const aiChat = document.getElementById('aiChat');
        const aiInput = document.getElementById('aiInput');
        const aiChatBody = document.getElementById('aiChatBody');


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wraith Air Drums and Diver Synth Apps</title>
    <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
    <style>
        /* AI Assistant Styles */
        .ai-button {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background-color: #4F46E5;
            color: white;
            border-radius: 50%;
            width: 60px;
            height: 60px;
            display: flex;
            justify-content: center;
            align-items: center;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            cursor: pointer;
            z-index: 1000;
        }

        .ai-chat {
            position: fixed;
            bottom: 90px;
            right: 20px;
            background: white;
            width: 350px;
            max-height: 400px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            overflow: hidden;
            transform: scale(0);
            transform-origin: bottom right;
            transition: transform 0.3s ease-in-out;
            z-index: 1000;
        }

        .ai-chat.open {
            transform: scale(1);
        }

        .ai-chat-header {
            background-color: #4F46E5;
            color: white;
            padding: 10px;
            font-size: 16px;
            font-weight: bold;
            text-align: center;
        }

        .ai-chat-body {
            padding: 10px;
            overflow-y: auto;
            max-height: 300px;
            font-size: 14px;
        }

        .ai-chat-footer {
            display: flex;
            padding: 10px;
            border-top: 1px solid #ddd;
        }

        .ai-chat-footer input {
            flex: 1;
            padding: 8px;
            border: 1px solid #ddd;
            border-radius: 4px;
            margin-right: 10px;
        }

        .ai-chat-footer button {
            background-color: #4F46E5;
            color: white;
            border: none;
            padding: 8px 12px;
            border-radius: 4px;
            cursor: pointer;
        }

        .ai-chat-footer button:hover {
            background-color: #3B3AAE;
        }
    </style>
</head>
<body class="bg-gray-100 text-gray-800">
    <div class="container mx-auto p-6">
        <!-- Existing Content -->
        <h1 class="text-4xl font-bold mb-4">Wraith Air Drums</h1>
        <p class="italic mb-6">By LuminousGloomofSilence and Eric Heinricy</p>
        <p class="mb-6 text-lg">Unleash your creativity with our 8 voice polyphonic drum synthesizer app, designed for musicians on the go!</p>

        <!-- Additional content omitted for brevity -->
    </div>

    <!-- AI Assistant -->
    <div class="ai-button" id="aiButton" title="Ask me anything!">
        <span>AI</span>
    </div>

    <div class="ai-chat" id="aiChat">
        <div class="ai-chat-header">Need Help?</div>
        <div class="ai-chat-body" id="aiChatBody">
            <p>Hello! How can I assist you today?</p>
        </div>
        <div class="ai-chat-footer">
            <input type="text" id="aiInput" placeholder="Type your question here...">
            <button id="aiSend">Send</button>
        </div>
    </div>

    <script>
        const aiButton = document.getElementById('aiButton');
        const aiChat = document.getElementById('aiChat');
        const aiInput = document.getElementById('aiInput');
        const aiChatBody = document.getElementById('aiChatBody');

        aiButton.addEventListener('click', () => {
            aiChat.classList.toggle('open');
        });

        document.getElementById('aiSend').addEventListener('click', () => {
            const userMessage = aiInput.value.trim();
            if (userMessage) {
                const userMessageElem = document.createElement('p');
                userMessageElem.textContent = `You: ${userMessage}`;
                aiChatBody.appendChild(userMessageElem);

                const aiResponseElem = document.createElement('p');
                aiResponseElem.textContent = "AI: I'll get back to you on that!";
                aiResponseElem.style.color = '#555';
                aiChatBody.appendChild(aiResponseElem);

                aiChatBody.scrollTop = aiChatBody.scrollHeight;
                aiInput.value = '';
            }
        });
    </script>
</body>
</html>

wiki!
