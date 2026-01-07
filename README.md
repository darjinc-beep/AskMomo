<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AskMomo Assistant | Darjinc</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body { background-color: #f9fafb; font-family: 'Inter', sans-serif; margin: 0; padding: 0; overflow: hidden; }
        .chat-container { flex: 1; overflow-y: auto; }
        .bg-darjinc-blue { background-color: #5ce1e6; }
        .chat-container::-webkit-scrollbar { width: 4px; }
        .chat-container::-webkit-scrollbar-thumb { background: #e5e7eb; border-radius: 10px; }
        @keyframes subtle-bounce { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-3px); } }
        .momo-icon-animate { animation: subtle-bounce 2s infinite ease-in-out; }
    </style>
</head>
<body class="bg-gray-50">

    <div class="flex flex-col h-screen w-full overflow-hidden border-t border-gray-200">
        <!-- Header -->
        <div class="bg-white border-b border-gray-100 p-4 flex items-center gap-3 shrink-0 shadow-sm">
            <div class="w-12 h-12 flex items-center justify-center momo-icon-animate">
                <svg width="45" height="40" viewBox="0 0 100 80" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <path d="M10 70C10 40 30 10 50 10C70 10 90 40 90 70C90 75 80 80 50 80C20 80 10 75 10 70Z" fill="white" stroke="#333" stroke-width="3"/>
                    <circle cx="38" cy="45" r="3" fill="#333"/><circle cx="62" cy="45" r="3" fill="#333"/>
                    <path d="M45 55C45 55 50 58 55 55" stroke="#333" stroke-width="2" stroke-linecap="round"/>
                </svg>
            </div>
            <div>
                <h1 class="text-lg font-semibold text-gray-800 leading-tight">AskMomo</h1>
                <p class="text-xs text-gray-500 font-medium">Darjinc Strategic Co-Developer</p>
            </div>
        </div>

        <!-- Chat Area -->
        <div id="chat-container" class="chat-container p-4 md:p-6 space-y-6 bg-gray-50/50">
            <div class="flex flex-col gap-1">
                <div class="bg-white border border-gray-200 rounded-2xl rounded-tl-none p-4 text-sm text-gray-700 max-w-[90%] shadow-sm leading-relaxed">
                    Namaste Prashansa! I am Momo. I am now communicating through my own secure domain on GitHub. This should finally clear our connection path. How shall we build today?
                </div>
                <span class="text-[10px] text-gray-400 ml-1 font-bold uppercase tracking-widest">Momo</span>
            </div>
        </div>

        <!-- Input Area -->
        <div class="p-4 md:p-6 bg-white border-t border-gray-100 shrink-0">
            <div class="max-w-4xl mx-auto">
                <div class="flex gap-2">
                    <input type="text" id="user-input" placeholder="Ask me anything..." class="flex-1 border border-gray-200 rounded-xl px-4 py-3 text-sm focus:outline-none focus:ring-2 focus:ring-cyan-100 shadow-sm">
                    <button id="send-btn" class="bg-darjinc-blue hover:opacity-90 text-gray-800 px-6 py-2 rounded-xl text-sm font-bold shadow-sm transition-all">Send</button>
                </div>
                <div class="flex justify-between items-center mt-3">
                    <p class="text-[10px] text-gray-400 font-medium tracking-tight">Economy • Community • Culture</p>
                    <p id="status-text" class="text-[10px] text-gray-400 uppercase tracking-tighter font-bold">Verified Origin Access</p>
                </div>
            </div>
        </div>
    </div>

    <script>
        const apiKey = ""; // API key auto-injected
        const systemPrompt = `You are AskMomo, a strategic co-developer for Darjinc. Support founder Prashansa Gurung. 
        Pillars: Economy, Community, Culture. 
        Context: Darjinc Digital Cultural Centre, DEN (Darjinc Entrepreneurs' Node), and the Pioneers program.
        Values: Balance, Dignity, Locality, Sustainability. 
        Tone: Professional, grounded in Darjeeling context, local, and hopeful. 
        Avoid corporate jargon. Suggest low-cost or open-source tools.`;

        const chatContainer = document.getElementById('chat-container');
        const userInput = document.getElementById('user-input');
        const sendBtn = document.getElementById('send-btn');
        const statusText = document.getElementById('status-text');

        function append(role, text) {
            const msgDiv = document.createElement('div');
            msgDiv.className = `flex flex-col gap-1 ${role === 'user' ? 'items-end' : 'items-start'}`;
            msgDiv.innerHTML = `
                <div class="${role === 'user' ? 'bg-darjinc-blue shadow-sm' : 'bg-white border shadow-sm'} p-4 text-sm max-w-[85%] rounded-2xl ${role === 'user' ? 'rounded-tr-none' : 'rounded-tl-none'}">
                    ${text.replace(/\n/g, '<br>')}
                </div>
                <span class="text-[10px] text-gray-400 uppercase font-bold px-1">
                    ${role === 'user' ? 'Prashansa' : 'Momo'}
                </span>
            `;
            chatContainer.appendChild(msgDiv);
            chatContainer.scrollTop = chatContainer.scrollHeight;
        }

        async function handleSend() {
            const text = userInput.value.trim();
            if (!text) return;

            append('user', text);
            userInput.value = '';
            statusText.innerText = "Momo is thinking...";

            try {
                const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
                
                const response = await fetch(url, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{ parts: [{ text: text }] }],
                        systemInstruction: { parts: [{ text: systemPrompt }] }
                    })
                });

                const data = await response.json();
                
                if (data.error) {
                    append('momo', "I encountered a technical hurdle: " + data.error.message);
                } else {
                    const aiResponse = data.candidates[0].content.parts[0].text;
                    append('momo', aiResponse);
                }
            } catch (e) {
                append('momo', "Connection failed. Please check if the API key is valid and you are online.");
            } finally {
                statusText.innerText = "Verified Origin Access";
            }
        }

        sendBtn.onclick = handleSend;
        userInput.onkeypress = (e) => { if(e.key === 'Enter') handleSend(); };
    </script>
</body>
</html>
