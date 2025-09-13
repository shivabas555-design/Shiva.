# Shiva.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FunderPro Pro Digital Flyer</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
        }
    </style>
</head>
<body class="flex items-center justify-center min-h-screen p-4">

    <div class="max-w-md w-full bg-white rounded-3xl shadow-2xl overflow-hidden transform transition-transform duration-500 hover:scale-105">

        <!-- Header with gradient and logo -->
        <div class="bg-gradient-to-br from-indigo-600 to-purple-800 p-8 flex flex-col items-center text-center text-white">
            <svg class="h-16 w-16 mb-4 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.592 1M12 8c-.111 0-.222.01-.333.02M12 8c-.352 0-.68.1-1 .272M9 12c.745 0 1.5.152 2.22-.44M9 12c-1.11 0-2.08-.402-2.592-1M9 12c-.352 0-.68-.1-1-.272M9 12c-.111 0-.222-.01-.333-.02M9 12c-.745 0-1.5.152-2.22-.44M15 12c-.745 0-1.5-.152-2.22-.44M15 12c1.11 0 2.08-.402 2.592-1M15 12c.352 0 .68.1 1 .272M15 12c.111 0 .222.01 .333.02M15 12c.745 0 1.5.152 2.22-.44M15 12c1.11 0 2.08-.402 2.592-1M15 12c.352 0 .68-.1 1-.272M15 12c-.111 0-.222-.01-.333-.02" />
            </svg>
            <h1 class="text-4xl font-bold tracking-tight">FunderPro Pro</h1>
            <p class="mt-2 text-lg opacity-80">Your Partner in Financial Growth</p>
        </div>

        <!-- Main Content -->
        <div class="p-8">
            <h2 class="text-2xl font-bold text-gray-800 mb-4 text-center">Unlock Your Potential</h2>
            <p class="text-gray-600 mb-6 text-center">
                Join our network of professional financial affiliates and start earning today.
                We provide the tools, resources, and support you need to succeed.
            </p>

            <!-- Affiliate Code Section -->
            <div class="mb-6 bg-gray-100 rounded-xl p-4 border-2 border-dashed border-gray-300 transition-all duration-300 hover:border-indigo-500">
                <p class="text-sm font-semibold text-gray-500 uppercase tracking-wider mb-2 text-center">
                    Your Affiliate Code
                </p>
                <div class="flex justify-center items-center">
                    <span id="affiliate-code" class="text-2xl font-mono font-bold text-indigo-600 select-all tracking-wide">
                        FP2025PRO
                    </span>
                    <button id="copy-button" class="ml-4 p-2 bg-indigo-500 text-white rounded-lg hover:bg-indigo-600 transition-colors duration-300 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-offset-2">
                        <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7v4h4V7M8 7v4h4V7m-4 0a2 2 0 012-2h4a2 2 0 012 2v4a2 2 0 01-2 2h-4a2 2 0 01-2-2V7zM16 17v4h4v-4m-4 0v4h4v-4m-4 0a2 2 0 012-2h4a2 2 0 012 2v4a2 2 0 01-2 2h-4a2 2 0 01-2-2v-4zM16 7h4v4h-4zM8 17h4v4h-4zM16 12h4v4h-4zM8 12h4v4h-4zM8 7h4v4h-4zM16 7h4v4h-4zM12 17h4v4h-4zM12 12h4v4h-4zM12 7h4v4h-4z" />
                        </svg>
                    </button>
                </div>
                <div id="copy-message" class="text-center mt-2 text-sm text-green-600 opacity-0 transition-opacity duration-300">
                    Copied!
                </div>
            </div>

            <!-- Call to Action -->
            <a href="#" class="block w-full text-center py-3 bg-indigo-600 text-white font-semibold rounded-xl hover:bg-indigo-700 transition-colors duration-300 focus:outline-none focus:ring-2 focus:ring-indigo-600 focus:ring-offset-2">
                Join Our Affiliate Program
            </a>
            
            <p class="text-xs text-gray-400 mt-4 text-center">
                Terms and conditions apply.
            </p>
        </div>

    </div>

    <script>
        const copyButton = document.getElementById('copy-button');
        const affiliateCode = document.getElementById('affiliate-code');
        const copyMessage = document.getElementById('copy-message');

        copyButton.addEventListener('click', () => {
            const code = affiliateCode.innerText;
            try {
                // Use the older, more compatible method for clipboard access
                const tempInput = document.createElement('input');
                document.body.appendChild(tempInput);
                tempInput.value = code;
                tempInput.select();
                document.execCommand('copy');
                document.body.removeChild(tempInput);

                copyMessage.classList.remove('opacity-0');
                copyMessage.classList.add('opacity-100');
                setTimeout(() => {
                    copyMessage.classList.remove('opacity-100');
                    copyMessage.classList.add('opacity-0');
                }, 2000);
            } catch (err) {
                console.error('Failed to copy text: ', err);
            }
        });
    </script>

</body>
</html>

