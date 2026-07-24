<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#2563eb">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Salomat AI">
    <link rel="manifest" href="data:application/json,{
      &quot;name&quot;: &quot;Salomat AI Pro&quot;,
      &quot;short_name&quot;: &quot;Salomat AI&quot;,
      &quot;description&quot;: &quot;Умный ИИ-помощник&quot;,
      &quot;start_url&quot;: &quot;./&quot;,
      &quot;display&quot;: &quot;standalone&quot;,
      &quot;background_color&quot;: &quot;#212121&quot;,
      &quot;theme_color&quot;: &quot;#2563eb&quot;,
      &quot;icons&quot;: [
        {
          &quot;src&quot;: &quot;data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 512 512'%3E%3Crect width='512' height='512' rx='100' fill='%232563eb'/%3E%3Ctext x='256' y='360' font-size='280' text-anchor='middle' fill='white' font-family='Arial, sans-serif' font-weight='bold'%3ES%3C/text%3E%3C/svg%3E&quot;,
          &quot;sizes&quot;: &quot;512x512&quot;,
          &quot;type&quot;: &quot;image/svg+xml&quot;,
          &quot;purpose&quot;: &quot;any maskable&quot;
        },
        {
          &quot;src&quot;: &quot;data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 192 192'%3E%3Crect width='192' height='192' rx='40' fill='%232563eb'/%3E%3Ctext x='96' y='135' font-size='105' text-anchor='middle' fill='white' font-family='Arial, sans-serif' font-weight='bold'%3ES%3C/text%3E%3C/svg%3E&quot;,
          &quot;sizes&quot;: &quot;192x192&quot;,
          &quot;type&quot;: &quot;image/svg+xml&quot;
        }
      ]
    }">
    <title>Salomat AI Pro</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --bg: #212121;
            --sidebar-bg: #171717;
            --surface: #2f2f2f;
            --blue: #2563eb;
            --blue2: #3b82f6;
            --text: #ececec;
            --muted: #8e8ea0;
            --border: #383838;
            --shadow: rgba(0, 0, 0, 0.5);
            --input-bg: #2f2f2f;
            --hover-bg: rgba(37, 99, 235, 0.1);
            --welcome-text: #8e8ea0;
            --msg-user: #2f2f2f;
            --msg-ai: #2f2f2f;
            --msg-user-text: #ececec;
            --msg-ai-text: #ececec;
            --bubble-radius: 18px;
            --font-size: 14px;
        }

        [data-theme="light"] {
            --bg: #f5f5f5;
            --sidebar-bg: #ffffff;
            --surface: #e8e8e8;
            --text: #1a1a1a;
            --muted: #666666;
            --border: #d0d0d0;
            --shadow: rgba(0, 0, 0, 0.1);
            --input-bg: #ffffff;
            --hover-bg: rgba(37, 99, 235, 0.08);
            --welcome-text: #666666;
            --msg-user: #d0d0d0;
            --msg-ai: #ffffff;
            --msg-user-text: #1a1a1a;
            --msg-ai-text: #1a1a1a;
        }

        [data-font="small"] {
            --font-size: 12px;
        }
        [data-font="medium"] {
            --font-size: 14px;
        }
        [data-font="large"] {
            --font-size: 16px;
        }
        [data-font="xlarge"] {
            --font-size: 18px;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: var(--bg);
            color: var(--text);
            height: 100dvh;
            display: flex;
            flex-direction: column;
            overflow: hidden;
            transition: background 0.3s ease, color 0.3s ease;
            font-size: var(--font-size);
            -webkit-tap-highlight-color: transparent;
            user-select: none;
            -webkit-user-select: none;
        }

        #overlay {
            display: none;
            position: fixed;
            inset: 0;
            background: var(--shadow);
            z-index: 100;
        }
        #overlay.open {
            display: block;
        }

        #sidebar {
            position: fixed;
            top: 0;
            left: 0;
            height: 100%;
            width: 280px;
            background: var(--sidebar-bg);
            z-index: 200;
            transform: translateX(-100%);
            transition: transform 0.3s ease;
            display: flex;
            flex-direction: column;
        }
        #sidebar.open {
            transform: translateX(0);
        }

        .sidebar-header {
            padding: 20px 16px 12px;
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
        }
        .sidebar-logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .sidebar-logo-icon {
            width: 32px;
            height: 32px;
            background: linear-gradient(135deg, var(--blue), var(--blue2));
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 14px;
            color: white;
        }
        .sidebar-logo span {
            font-weight: 600;
            font-size: 15px;
        }
        #close-sidebar {
            background: none;
            border: none;
            color: var(--muted);
            font-size: 20px;
            cursor: pointer;
            padding: 4px;
            border-radius: 6px;
        }
        #close-sidebar:hover {
            background: var(--surface);
        }

        .sidebar-actions {
            padding: 12px;
            border-bottom: 1px solid var(--border);
        }
        .new-chat-btn {
            width: 100%;
            padding: 11px 16px;
            background: linear-gradient(135deg, var(--blue), var(--blue2));
            border: none;
            border-radius: 10px;
            color: white;
            font-family: 'Inter', sans-serif;
            font-size: 14px;
            font-weight: 500;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .new-chat-btn:hover {
            opacity: 0.9;
        }
        .new-chat-btn.export-btn {
            background: linear-gradient(135deg, #10b981, #059669);
            margin-top: 6px;
        }
        .new-chat-btn.delete-all-btn {
            background: linear-gradient(135deg, #ef4444, #dc2626);
            margin-top: 6px;
        }

        .sidebar-section {
            padding: 12px 12px 6px;
        }
        .sidebar-section-title {
            font-size: 11px;
            color: var(--muted);
            text-transform: uppercase;
            letter-spacing: 0.5px;
            padding: 0 4px;
            margin-bottom: 6px;
        }

        #history-list {
            flex: 1;
            overflow-y: auto;
            padding: 0 12px 12px;
        }

        .history-item-wrapper {
            position: relative;
            margin-bottom: 2px;
            border-radius: 8px;
            overflow: hidden;
            transition: all 0.3s ease;
        }

        .history-item {
            padding: 10px 12px;
            border-radius: 8px;
            font-size: 13px;
            color: var(--muted);
            cursor: pointer;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
            transition: background 0.15s, color 0.15s;
            user-select: none;
            -webkit-user-select: none;
        }

        .history-item:hover {
            background: var(--surface);
            color: var(--text);
        }

        .delete-chat-btn {
            position: absolute;
            right: 8px;
            top: 50%;
            transform: translateY(-50%);
            background: #ff2d55;
            border: none;
            border-radius: 6px;
            color: white;
            padding: 4px 10px;
            font-size: 11px;
            cursor: pointer;
            opacity: 0;
            transition: opacity 0.3s ease;
            font-family: 'Inter', sans-serif;
            font-weight: 500;
        }

        .history-item-wrapper.show-delete .delete-chat-btn {
            opacity: 1;
        }

        .delete-chat-btn:hover {
            background: #e0244a;
        }

        .history-item-wrapper.deleting {
            animation: slideOut 0.3s ease forwards;
        }

        @keyframes slideOut {
            0% {
                transform: translateX(0);
                opacity: 1;
                max-height: 50px;
            }
            100% {
                transform: translateX(-100%);
                opacity: 0;
                max-height: 0;
                margin: 0;
                padding: 0;
            }
        }

        .sidebar-bottom {
            padding: 12px;
            border-top: 1px solid var(--border);
        }
        .settings-btn {
            width: 100%;
            padding: 10px 16px;
            background: none;
            border: 1px solid var(--border);
            border-radius: 10px;
            color: var(--text);
            font-family: 'Inter', sans-serif;
            font-size: 14px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .settings-btn:hover {
            background: var(--surface);
        }

        header {
            background: var(--bg);
            border-bottom: 1px solid var(--border);
            padding: 14px 16px;
            display: flex;
            align-items: center;
            gap: 12px;
            position: relative;
            z-index: 10;
            flex-shrink: 0;
            transition: background 0.3s ease;
        }
        #menu-btn {
            background: none;
            border: none;
            color: var(--text);
            cursor: pointer;
            padding: 6px;
            border-radius: 8px;
            display: flex;
            flex-direction: column;
            gap: 4px;
            flex-shrink: 0;
        }
        #menu-btn:hover {
            background: var(--surface);
        }
        #menu-btn span {
            display: block;
            width: 20px;
            height: 2px;
            background: var(--text);
            border-radius: 2px;
        }
        .header-center {
            flex: 1;
            text-align: center;
        }
        .header-title {
            font-size: 17px;
            font-weight: 600;
            background: linear-gradient(90deg, #60a5fa, #3b82f6);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .header-sub {
            font-size: 11px;
            color: var(--muted);
            margin-top: 1px;
        }
        .header-right {
            width: 32px;
            flex-shrink: 0;
        }

        #messages {
            flex: 1;
            overflow-y: auto;
            padding: 12px 0;
            display: flex;
            flex-direction: column;
        }
        #messages::-webkit-scrollbar {
            width: 4px;
        }
        #messages::-webkit-scrollbar-thumb {
            background: var(--border);
            border-radius: 10px;
        }

        .welcome {
            flex: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 40px 24px;
            text-align: center;
            animation: fadeIn 0.5s ease;
        }
        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        .welcome-logo {
            width: 64px;
            height: 64px;
            background: linear-gradient(135deg, var(--blue), var(--blue2));
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 28px;
            font-weight: 700;
            color: white;
            margin-bottom: 20px;
            box-shadow: 0 8px 30px rgba(37, 99, 235, 0.4);
        }
        .welcome h2 {
            font-size: 22px;
            font-weight: 600;
            margin-bottom: 10px;
        }
        .welcome-greeting {
            font-size: 15px;
            color: var(--welcome-text);
            line-height: 1.6;
        }
        .welcome-greeting strong {
            color: #60a5fa;
        }
        .suggestions {
            display: flex;
            flex-direction: column;
            gap: 8px;
            margin-top: 24px;
            width: 100%;
            max-width: 320px;
        }
        .suggestion-btn {
            padding: 12px 16px;
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: 12px;
            color: var(--text);
            font-family: 'Inter', sans-serif;
            font-size: 13px;
            cursor: pointer;
            text-align: left;
            transition: all 0.2s;
            position: relative;
        }
        .suggestion-btn:hover {
            border-color: var(--blue);
            background: var(--hover-bg);
        }
        .suggestion-btn:active {
            transform: scale(0.97);
        }
        .suggestion-btn.loading {
            opacity: 0.6;
            pointer-events: none;
        }
        .suggestion-btn .spinner {
            display: none;
            position: absolute;
            right: 12px;
            top: 50%;
            transform: translateY(-50%);
            width: 16px;
            height: 16px;
            border: 2px solid var(--border);
            border-top: 2px solid var(--blue);
            border-radius: 50%;
            animation: spin 0.8s linear infinite;
        }
        .suggestion-btn.loading .spinner {
            display: block;
        }
        @keyframes spin {
            0% {
                transform: translateY(-50%) rotate(0deg);
            }
            100% {
                transform: translateY(-50%) rotate(360deg);
            }
        }

        .msg-row {
            padding: 4px 16px;
            animation: fadeIn 0.3s ease;
            display: flex;
            gap: 10px;
        }

        .msg-row.user {
            justify-content: flex-end;
        }

        .msg-row.ai {
            justify-content: flex-start;
            gap: 10px;
        }

        .ai-avatar {
            width: 30px;
            height: 30px;
            background: linear-gradient(135deg, var(--blue), var(--blue2));
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 12px;
            font-weight: 700;
            color: white;
            flex-shrink: 0;
            margin-top: 2px;
        }

        .bubble {
            max-width: 80%;
            padding: 12px 16px;
            border-radius: var(--bubble-radius);
            font-size: var(--font-size);
            line-height: 1.7;
            word-break: break-word;
            position: relative;
        }

        .msg-row.user .bubble {
            background: var(--msg-user);
            color: var(--msg-user-text);
            border-radius: 18px 18px 4px 18px;
        }

        .msg-row.ai .bubble {
            background: var(--msg-ai);
            color: var(--msg-ai-text);
            border-radius: 18px 18px 18px 4px;
            padding: 12px 16px;
            max-width: calc(100% - 50px);
            white-space: pre-wrap;
        }

        .msg-row .bubble .time {
            font-size: 10px;
            color: var(--muted);
            margin-top: 4px;
            display: block;
            text-align: right;
            opacity: 0.7;
        }

        .bubble a {
            color: #60a5fa;
            text-decoration: underline;
            cursor: pointer;
        }
        .bubble a:hover {
            color: #93bbfc;
        }

        .bubble p {
            margin-bottom: 8px;
        }
        .bubble ul,
        .bubble ol {
            padding-left: 20px;
            margin-bottom: 8px;
        }
        .bubble h1,
        .bubble h2,
        .bubble h3 {
            margin: 12px 0 6px 0;
            font-weight: 600;
        }
        .bubble blockquote {
            border-left: 4px solid var(--blue);
            padding-left: 12px;
            margin: 8px 0;
            color: var(--muted);
        }
        .bubble code {
            background: var(--surface);
            padding: 2px 6px;
            border-radius: 4px;
            font-family: monospace;
            font-size: 0.9em;
        }
        .bubble pre {
            background: var(--surface);
            padding: 12px;
            border-radius: 8px;
            overflow-x: auto;
            margin: 8px 0;
            border: 1px solid var(--border);
        }
        .bubble pre code {
            background: none;
            padding: 0;
        }
        .bubble .highlight {
            background: rgba(37, 99, 235, 0.15);
            padding: 2px 6px;
            border-radius: 4px;
        }
        .bubble .bold {
            font-weight: 700;
        }
        .bubble .italic {
            font-style: italic;
        }

        .typing-cursor {
            display: inline-block;
            width: 2px;
            height: 1em;
            background: var(--blue);
            margin-left: 2px;
            animation: blink 0.8s infinite;
            vertical-align: text-bottom;
        }
        @keyframes blink {
            0%,
            50% {
                opacity: 1;
            }
            51%,
            100% {
                opacity: 0;
            }
        }

        .typing-dots {
            display: flex;
            gap: 5px;
            padding: 8px 4px;
        }
        .typing-dots span {
            width: 7px;
            height: 7px;
            background: var(--blue2);
            border-radius: 50%;
            animation: bounce 1.2s infinite;
        }
        .typing-dots span:nth-child(2) {
            animation-delay: 0.2s;
        }
        .typing-dots span:nth-child(3) {
            animation-delay: 0.4s;
        }
        @keyframes bounce {
            0%,
            60%,
            100% {
                transform: translateY(0);
                opacity: 0.4;
            }
            30% {
                transform: translateY(-6px);
                opacity: 1;
            }
        }

        .file-preview {
            display: inline-block;
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 6px 12px;
            margin: 4px 0;
            font-size: 12px;
            color: var(--muted);
        }
        .file-preview span {
            margin-right: 6px;
        }

        .generated-img {
            max-width: 100%;
            border-radius: 12px;
            margin-top: 8px;
            display: block;
            border: 1px solid var(--border);
        }

        .voice-btn {
            margin-top: 6px;
            padding: 5px 12px;
            background: rgba(37, 99, 235, 0.15);
            border: 1px solid var(--blue);
            border-radius: 20px;
            color: #60a5fa;
            font-size: 12px;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 5px;
        }
        .voice-btn:hover {
            background: rgba(37, 99, 235, 0.25);
        }

        .message-actions {
            display: flex;
            flex-wrap: wrap;
            gap: 2px;
            margin-top: 8px;
            padding-top: 6px;
            border-top: 1px solid var(--border);
        }

        .message-actions .action-btn {
            width: 32px;
            height: 32px;
            background: none;
            border: none;
            border-radius: 50%;
            color: var(--muted);
            font-size: 16px;
            cursor: pointer;
            transition: all 0.2s;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .message-actions .action-btn:hover {
            background: var(--hover-bg);
            color: #60a5fa;
        }

        .message-actions .action-btn.copied {
            color: #10b981;
            background: rgba(16, 185, 129, 0.15);
        }

        .message-actions .action-btn.loading-action {
            animation: spin 0.8s linear infinite;
        }

        .msg-row.user .bubble {
            position: relative;
        }

        .edit-btn {
            position: absolute;
            top: 4px;
            right: 4px;
            background: none;
            border: none;
            color: var(--muted);
            font-size: 14px;
            cursor: pointer;
            opacity: 0;
            transition: opacity 0.2s;
            padding: 4px;
            border-radius: 6px;
        }

        .msg-row.user:hover .edit-btn {
            opacity: 0.7;
        }

        .edit-btn:hover {
            opacity: 1 !important;
            background: var(--hover-bg);
            color: #60a5fa;
        }

        .edit-mode textarea {
            width: 100%;
            background: var(--surface);
            border: 1px solid var(--blue);
            border-radius: 12px;
            color: var(--text);
            font-family: 'Inter', sans-serif;
            font-size: 14px;
            padding: 8px 12px;
            resize: vertical;
            outline: none;
        }

        .edit-mode .edit-actions {
            display: flex;
            gap: 6px;
            margin-top: 6px;
        }

        .edit-mode .edit-actions button {
            padding: 4px 12px;
            border: none;
            border-radius: 8px;
            font-family: 'Inter', sans-serif;
            font-size: 12px;
            cursor: pointer;
            transition: all 0.2s;
        }

        .edit-mode .edit-actions .save-edit {
            background: var(--blue);
            color: white;
        }

        .edit-mode .edit-actions .save-edit:hover {
            opacity: 0.9;
        }

        .edit-mode .edit-actions .cancel-edit {
            background: var(--surface);
            color: var(--muted);
        }

        .edit-mode .edit-actions .cancel-edit:hover {
            background: var(--border);
        }

        .tool-btn.web-mode {
            border-color: #8b5cf6;
            color: #8b5cf6;
        }

        .tool-btn.web-mode.active {
            background: rgba(139, 92, 246, 0.15);
            border-color: #8b5cf6;
            color: #8b5cf6;
        }

        @keyframes spin {
            0% {
                transform: rotate(0deg);
            }
            100% {
                transform: rotate(360deg);
            }
        }

        .input-area {
            padding: 12px 16px 20px;
            background: var(--bg);
            flex-shrink: 0;
            transition: background 0.3s ease;
        }
        .input-toolbar {
            display: flex;
            gap: 6px;
            margin-bottom: 8px;
            flex-wrap: wrap;
        }
        .tool-btn {
            padding: 6px 12px;
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: 20px;
            color: var(--muted);
            font-family: 'Inter', sans-serif;
            font-size: 12px;
            cursor: pointer;
            transition: all 0.2s;
        }
        .tool-btn:hover,
        .tool-btn.active {
            border-color: var(--blue);
            color: #60a5fa;
            background: var(--hover-bg);
        }
        .tool-btn.listening {
            border-color: #ff2d55;
            color: #ff2d55;
            background: rgba(255, 45, 85, 0.15);
            animation: pulse 1s infinite;
        }
        @keyframes pulse {
            0%,
            100% {
                transform: scale(1);
            }
            50% {
                transform: scale(1.05);
            }
        }
        .input-wrap {
            display: flex;
            align-items: flex-end;
            gap: 8px;
            background: var(--input-bg);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 10px 10px 10px 16px;
            transition: border-color 0.2s;
        }
        .input-wrap:focus-within {
            border-color: var(--blue);
            box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.15);
        }
        textarea {
            flex: 1;
            background: none;
            border: none;
            outline: none;
            color: var(--text);
            font-family: 'Inter', sans-serif;
            font-size: 15px;
            resize: none;
            max-height: 120px;
            min-height: 24px;
            line-height: 1.5;
            padding: 3px 0;
        }
        textarea::placeholder {
            color: var(--muted);
        }
        #send-btn {
            width: 38px;
            height: 38px;
            background: linear-gradient(135deg, var(--blue), var(--blue2));
            border: none;
            border-radius: 10px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
            transition: opacity 0.15s, transform 0.15s;
            box-shadow: 0 2px 10px rgba(37, 99, 235, 0.4);
        }
        #send-btn:hover {
            opacity: 0.9;
            transform: scale(1.05);
        }
        #send-btn:active {
            transform: scale(0.95);
        }
        #send-btn:disabled {
            opacity: 0.3;
            cursor: not-allowed;
            transform: none;
        }
        #send-btn svg {
            width: 16px;
            height: 16px;
            fill: white;
        }
        .input-hint {
            text-align: center;
            font-size: 11px;
            color: var(--muted);
            margin-top: 8px;
            opacity: 0.6;
        }

        #file-input {
            display: none;
        }

        #settings-modal {
            display: none;
            position: fixed;
            inset: 0;
            z-index: 300;
            background: rgba(0, 0, 0, 0.6);
            align-items: center;
            justify-content: center;
            padding: 20px;
            overflow-y: auto;
        }
        #settings-modal.open {
            display: flex;
        }
        .modal-box {
            background: var(--sidebar-bg);
            border: 1px solid var(--border);
            border-radius: 16px;
            width: 100%;
            max-width: 400px;
            padding: 24px;
            transition: background 0.3s ease;
            max-height: 90vh;
            overflow-y: auto;
        }
        .modal-title {
            font-size: 17px;
            font-weight: 600;
            margin-bottom: 20px;
        }
        .setting-row {
            margin-bottom: 16px;
        }
        .setting-label {
            font-size: 13px;
            color: var(--muted);
            margin-bottom: 6px;
            display: block;
        }
        .setting-input {
            width: 100%;
            padding: 10px 14px;
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: 10px;
            color: var(--text);
            font-family: 'Inter', sans-serif;
            font-size: 14px;
            outline: none;
            transition: background 0.3s ease;
        }
        .setting-input:focus {
            border-color: var(--blue);
        }
        .modal-btns {
            display: flex;
            gap: 8px;
            margin-top: 20px;
        }
        .modal-cancel {
            flex: 1;
            padding: 10px;
            background: none;
            border: 1px solid var(--border);
            border-radius: 10px;
            color: var(--text);
            font-family: 'Inter', sans-serif;
            font-size: 14px;
            cursor: pointer;
            transition: background 0.2s;
        }
        .modal-cancel:hover {
            background: var(--surface);
        }
        .modal-save {
            flex: 1;
            padding: 10px;
            background: linear-gradient(135deg, var(--blue), var(--blue2));
            border: none;
            border-radius: 10px;
            color: white;
            font-family: 'Inter', sans-serif;
            font-size: 14px;
            font-weight: 500;
            cursor: pointer;
        }

        .print-speed-control {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-top: 8px;
        }
        .print-speed-control label {
            font-size: 12px;
            color: var(--muted);
        }
        .print-speed-control input[type="range"] {
            flex: 1;
            accent-color: var(--blue);
            background: var(--surface);
            height: 4px;
            border-radius: 2px;
            outline: none;
        }
        .print-speed-control span {
            font-size: 12px;
            color: var(--text);
            min-width: 35px;
        }

        .switch-container {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 4px 0;
        }
        .switch {
            position: relative;
            width: 44px;
            height: 24px;
            background: var(--surface);
            border-radius: 12px;
            cursor: pointer;
            transition: background 0.3s;
            border: 1px solid var(--border);
            flex-shrink: 0;
        }
        .switch.active {
            background: var(--blue);
            border-color: var(--blue);
        }
        .switch .slider {
            position: absolute;
            top: 2px;
            left: 2px;
            width: 18px;
            height: 18px;
            background: white;
            border-radius: 50%;
            transition: transform 0.3s;
        }
        .switch.active .slider {
            transform: translateX(20px);
        }

        .mode-selector {
            display: flex;
            gap: 4px;
            flex-wrap: wrap;
        }
        .mode-btn {
            padding: 4px 10px;
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: 12px;
            color: var(--muted);
            font-size: 11px;
            cursor: pointer;
            transition: all 0.2s;
            font-family: 'Inter', sans-serif;
        }
        .mode-btn:hover {
            border-color: var(--blue);
            color: #60a5fa;
        }
        .mode-btn.active {
            border-color: var(--blue);
            background: var(--hover-bg);
            color: #60a5fa;
        }

        .lang-selector {
            display: flex;
            gap: 4px;
            flex-wrap: wrap;
        }
        .lang-btn {
            padding: 4px 12px;
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: 12px;
            color: var(--muted);
            font-size: 12px;
            cursor: pointer;
            transition: all 0.2s;
            font-family: 'Inter', sans-serif;
        }
        .lang-btn:hover {
            border-color: var(--blue);
            color: #60a5fa;
        }
        .lang-btn.active {
            border-color: var(--blue);
            background: var(--hover-bg);
            color: #60a5fa;
        }

        .font-selector {
            display: flex;
            gap: 4px;
            flex-wrap: wrap;
        }
        .font-btn {
            padding: 4px 12px;
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: 12px;
            color: var(--muted);
            font-size: 12px;
            cursor: pointer;
            transition: all 0.2s;
            font-family: 'Inter', sans-serif;
        }
        .font-btn:hover {
            border-color: var(--blue);
            color: #60a5fa;
        }
        .font-btn.active {
            border-color: var(--blue);
            background: var(--hover-bg);
            color: #60a5fa;
        }

        .stat-row {
            display: flex;
            justify-content: space-between;
            padding: 6px 0;
            border-bottom: 1px solid var(--border);
            font-size: 13px;
        }
        .stat-row:last-child {
            border-bottom: none;
        }
        .stat-label {
            color: var(--muted);
        }
        .stat-value {
            color: var(--text);
            font-weight: 500;
        }

        .danger-btn {
            width: 100%;
            padding: 10px;
            background: #ef4444;
            border: none;
            border-radius: 10px;
            color: white;
            font-family: 'Inter', sans-serif;
            font-size: 14px;
            font-weight: 500;
            cursor: pointer;
            transition: background 0.2s;
        }
        .danger-btn:hover {
            background: #dc2626;
        }

        /* ========================================
           PWA - УВЕДОМЛЕНИЕ ОБ УСТАНОВКЕ
           ======================================== */
        .install-banner {
            display: none;
            position: fixed;
            bottom: 80px;
            left: 50%;
            transform: translateX(-50%);
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 16px 20px;
            z-index: 50;
            max-width: 90%;
            width: 340px;
            box-shadow: 0 8px 30px var(--shadow);
            animation: slideUp 0.5s ease;
        }

        .install-banner.show {
            display: block;
        }

        @keyframes slideUp {
            from {
                transform: translateX(-50%) translateY(30px);
                opacity: 0;
            }
            to {
                transform: translateX(-50%) translateY(0);
                opacity: 1;
            }
        }

        .install-banner .install-title {
            font-size: 15px;
            font-weight: 600;
            margin-bottom: 4px;
        }

        .install-banner .install-desc {
            font-size: 12px;
            color: var(--muted);
            margin-bottom: 12px;
        }

        .install-banner .install-actions {
            display: flex;
            gap: 8px;
        }

        .install-banner .install-btn {
            padding: 8px 16px;
            background: var(--blue);
            border: none;
            border-radius: 10px;
            color: white;
            font-family: 'Inter', sans-serif;
            font-size: 13px;
            font-weight: 500;
            cursor: pointer;
            flex: 1;
        }

        .install-banner .install-btn:hover {
            opacity: 0.9;
        }

        .install-banner .install-close {
            padding: 8px 16px;
            background: none;
            border: 1px solid var(--border);
            border-radius: 10px;
            color: var(--muted);
            font-family: 'Inter', sans-serif;
            font-size: 13px;
            cursor: pointer;
        }

        .install-banner .install-close:hover {
            background: var(--surface);
        }

        @media (max-width: 480px) {
            .modal-box {
                padding: 16px;
                max-width: 100%;
            }
            .input-toolbar {
                gap: 4px;
            }
            .tool-btn {
                font-size: 10px;
                padding: 4px 8px;
            }
            .message-actions .action-btn {
                width: 28px;
                height: 28px;
                font-size: 14px;
            }
            .install-banner {
                bottom: 100px;
                width: 90%;
            }
        }
    </style>
</head>
<body>

    <div id="install-banner" class="install-banner">
        <div class="install-title">📲 Установить приложение</div>
        <div class="install-desc">Добавьте Salomat AI Pro на главный экран для быстрого доступа!</div>
        <div class="install-actions">
            <button class="install-btn" id="install-btn">📥 Установить</button>
            <button class="install-close" id="install-close">✕</button>
        </div>
    </div>

    <div id="overlay" onclick="closeSidebar()"></div>

    <div id="sidebar">
        <div class="sidebar-header">
            <div class="sidebar-logo">
                <div class="sidebar-logo-icon">S</div>
                <span>Salomat AI Pro</span>
            </div>
            <button id="close-sidebar" onclick="closeSidebar()">✕</button>
        </div>
        <div class="sidebar-actions">
            <button class="new-chat-btn" onclick="newChat()">✏️ Новый чат</button>
            <button class="new-chat-btn export-btn" onclick="exportChat()">💾 Сохранить чат</button>
            <button class="new-chat-btn delete-all-btn" onclick="deleteAllChats()">🗑️ Удалить всё</button>
        </div>
        <div class="sidebar-section">
            <div class="sidebar-section-title">История чатов</div>
        </div>
        <div id="history-list"></div>
        <div class="sidebar-bottom">
            <button class="settings-btn" onclick="openSettings()">⚙️ Настройки</button>
        </div>
    </div>

    <div id="settings-modal">
        <div class="modal-box">
            <div class="modal-title">⚙️ Настройки</div>

            <div class="setting-row">
                <div class="setting-label">👤 Ваше имя</div>
                <input class="setting-input" id="name-input" placeholder="Введите ваше имя" />
            </div>

            <div class="setting-row">
                <div class="setting-label">🌍 Язык интерфейса</div>
                <div class="lang-selector">
                    <button class="lang-btn active" data-lang="ru" onclick="setLanguage('ru')">🇷🇺 Русский</button>
                    <button class="lang-btn" data-lang="en" onclick="setLanguage('en')">🇬🇧 English</button>
                    <button class="lang-btn" data-lang="tj" onclick="setLanguage('tj')">🇹🇯 Тоҷикӣ</button>
                </div>
            </div>

            <div class="setting-row">
                <div class="setting-label">🌙 Тема оформления</div>
                <div class="switch-container">
                    <span style="font-size:13px;color:var(--muted)">Тёмная тема</span>
                    <div class="switch active" id="theme-switch" onclick="toggleTheme()">
                        <div class="slider"></div>
                    </div>
                </div>
            </div>

            <div class="setting-row">
                <div class="setting-label">📏 Размер шрифта</div>
                <div class="font-selector">
                    <button class="font-btn" data-font="small" onclick="setFontSize('small')">Маленький</button>
                    <button class="font-btn active" data-font="medium" onclick="setFontSize('medium')">Средний</button>
                    <button class="font-btn" data-font="large" onclick="setFontSize('large')">Большой</button>
                    <button class="font-btn" data-font="xlarge" onclick="setFontSize('xlarge')">Очень большой</button>
                </div>
            </div>

            <div class="setting-row">
                <div class="setting-label">🎭 Режим общения</div>
                <div class="mode-selector">
                    <button class="mode-btn active" data-mode="friendly" onclick="setMode('friendly')">🧘 Дружелюбный</button>
                    <button class="mode-btn" data-mode="scientist" onclick="setMode('scientist')">🤓 Учёный</button>
                    <button class="mode-btn" data-mode="funny" onclick="setMode('funny')">😂 Весёлый</button>
                    <button class="mode-btn" data-mode="brief" onclick="setMode('brief')">⚡ Краткий</button>
                </div>
            </div>

            <div class="setting-row">
                <div class="setting-label">⌨️ Эффект печати</div>
                <div class="switch-container">
                    <span style="font-size:13px;color:var(--muted)">Включить печать</span>
                    <div class="switch active" id="print-switch" onclick="togglePrintingSwitch()">
                        <div class="slider"></div>
                    </div>
                </div>
            </div>

            <div class="setting-row" id="speed-row">
                <div class="setting-label">Скорость печати</div>
                <div class="print-speed-control">
                    <label>🐢</label>
                    <input type="range" id="speed-slider" min="5" max="50" value="12" />
                    <label>🐇</label>
                    <span id="speed-label">12ms</span>
                </div>
            </div>

            <div class="setting-row">
                <div class="setting-label">🔔 Звук уведомлений</div>
                <div class="switch-container">
                    <span style="font-size:13px;color:var(--muted)">Включить звук</span>
                    <div class="switch active" id="sound-switch" onclick="toggleSound()">
                        <div class="slider"></div>
                    </div>
                </div>
            </div>

            <div class="setting-row">
                <div class="setting-label">📊 Статистика</div>
                <div class="stat-row">
                    <span class="stat-label">Всего сообщений</span>
                    <span class="stat-value" id="total-messages">0</span>
                </div>
                <div class="stat-row">
                    <span class="stat-label">Всего чатов</span>
                    <span class="stat-value" id="total-chats">0</span>
                </div>
                <div class="stat-row">
                    <span class="stat-label">Текущий режим</span>
                    <span class="stat-value" id="current-mode-display">🧘 Дружелюбный</span>
                </div>
            </div>

            <div class="setting-row">
                <div class="setting-label">🔒 Конфиденциальность</div>
                <button class="danger-btn" onclick="clearAllData()">🗑️ Очистить все данные</button>
                <p style="font-size:11px;color:var(--muted);margin-top:6px;">Удалит все чаты, настройки и историю.</p>
            </div>

            <div class="modal-btns">
                <button class="modal-cancel" onclick="closeSettings()">Закрыть</button>
                <button class="modal-save" onclick="saveSettings()">Сохранить</button>
            </div>
        </div>
    </div>

    <header>
        <button id="menu-btn" onclick="openSidebar()">
            <span></span><span></span><span></span>
        </button>
        <div class="header-center">
            <div class="header-title">Salomat AI Pro</div>
            <div class="header-sub" id="mode-display">🧘 Дружелюбный</div>
        </div>
        <div class="header-right"></div>
    </header>

    <div id="messages">
        <div class="welcome" id="welcome">
            <div class="welcome-logo">S</div>
            <h2>Salomat AI Pro 🤖</h2>
            <div class="welcome-greeting">
                Привет, <strong id="greeting-name">друг</strong>! 👋<br>
                Я знаю всё о времени, датах и событиях в мире!
            </div>
            <div class="suggestions">
                <button class="suggestion-btn" onclick="sendSuggestion('Какой сейчас день?', this)">
                    📅 Сегодня
                    <span class="spinner"></span>
                </button>
                <button class="suggestion-btn" onclick="sendSuggestion('Который час в Душанбе?', this)">
                    🕐 Время Душанбе
                    <span class="spinner"></span>
                </button>
                <button class="suggestion-btn" onclick="sendSuggestion('Какое сегодня число в США?', this)">
                    🌎 Время США
                    <span class="spinner"></span>
                </button>
            </div>
        </div>
    </div>

    <div class="input-area">
        <div class="input-toolbar">
            <button class="tool-btn" id="img-mode-btn" onclick="toggleImgMode()">🎨 Генерация</button>
            <button class="tool-btn" id="voice-mode-btn" onclick="toggleVoice()">🎙️ Озвучка</button>
            <button class="tool-btn" id="mic-btn" onclick="toggleMicrophone()">🎤 Голос</button>
            <button class="tool-btn" id="search-btn" onclick="toggleSearchMode()">🔍 Поиск</button>
            <button class="tool-btn web-mode" id="web-btn" onclick="toggleWebMode()">🌐 Веб</button>
            <button class="tool-btn" onclick="document.getElementById('file-input').click()">📎 Файл</button>
        </div>
        <div class="input-wrap">
            <textarea id="input" placeholder="Напиши сообщение..." rows="1"></textarea>
            <button id="send-btn">
                <svg viewBox="0 0 24 24"><path d="M2.01 21L23 12 2.01 3 2 10l15 2-15 2z"/></svg>
            </button>
        </div>
        <div id="file-preview-area" style="display:none; margin-top:6px;"></div>
        <div class="input-hint">📅 Время • 📎 Файлы • 🔗 Ссылки • 🌐 Веб</div>
    </div>

    <input type="file" id="file-input" accept=".pdf,.txt,.doc,.docx,.png,.jpg,.jpeg,.gif" multiple onchange="handleFileUpload(event)">

    <script>
        const API_KEY = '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';
        const MODEL = 'llama-3.3-70b-versatile';

        let history = [];
        let isLoading = false;
        let imgMode = false;
        let voiceEnabled = false;
        let printingEnabled = true;
        let printSpeed = 12;
        let searchMode = false;
        let webMode = false;
        let soundEnabled = true;
        let userName = localStorage.getItem('salomat_name') || '';
        let chatHistories = JSON.parse(localStorage.getItem('salomat_histories') || '[]');
        let recognition = null;
        let isListening = false;
        let currentChatId = null;
        let uploadedFiles = [];
        let currentMode = 'friendly';
        let currentLanguage = 'ru';
        let totalMessages = parseInt(localStorage.getItem('salomat_total_messages') || '0');
        let deferredPrompt = null;

        // ========================================
        // PWA - УСТАНОВКА ПРИЛОЖЕНИЯ
        // ========================================
        window.addEventListener('beforeinstallprompt', (e) => {
            e.preventDefault();
            deferredPrompt = e;
            document.getElementById('install-banner').classList.add('show');
        });

        document.getElementById('install-btn').addEventListener('click', async () => {
            if (deferredPrompt) {
                deferredPrompt.prompt();
                const result = await deferredPrompt.userChoice;
                if (result.outcome === 'accepted') {
                    console.log('✅ Приложение установлено!');
                } else {
                    console.log('❌ Установка отменена');
                }
                deferredPrompt = null;
                document.getElementById('install-banner').classList.remove('show');
            }
        });

        document.getElementById('install-close').addEventListener('click', () => {
            document.getElementById('install-banner').classList.remove('show');
        });

        // Если уже установлено — скрываем баннер
        window.addEventListener('appinstalled', () => {
            document.getElementById('install-banner').classList.remove('show');
            console.log('✅ Приложение успешно установлено!');
        });

        // ========================================
        // ДАННЫЕ О ВРЕМЕНИ
        // ========================================
        const timezones = {
            'душанбе': { timezone: 'Asia/Dushanbe', name: 'Душанбе' },
            'москва': { timezone: 'Europe/Moscow', name: 'Москва' },
            'таджикистан': { timezone: 'Asia/Dushanbe', name: 'Таджикистан' },
            'россия': { timezone: 'Europe/Moscow', name: 'Россия' },
            'нью-йорк': { timezone: 'America/New_York', name: 'Нью-Йорк' },
            'сша': { timezone: 'America/New_York', name: 'США' },
            'лондон': { timezone: 'Europe/London', name: 'Лондон' },
            'дубай': { timezone: 'Asia/Dubai', name: 'Дубай' },
            'токио': { timezone: 'Asia/Tokyo', name: 'Токио' },
            'пекин': { timezone: 'Asia/Shanghai', name: 'Пекин' },
            'берлин': { timezone: 'Europe/Berlin', name: 'Берлин' },
            'париж': { timezone: 'Europe/Paris', name: 'Париж' },
            'рим': { timezone: 'Europe/Rome', name: 'Рим' },
            'сидней': { timezone: 'Australia/Sydney', name: 'Сидней' },
        };

        function getCurrentTime(timezone = 'Asia/Dushanbe') {
            try {
                const now = new Date();
                const options = {
                    timeZone: timezone,
                    year: 'numeric',
                    month: 'long',
                    day: 'numeric',
                    weekday: 'long',
                    hour: '2-digit',
                    minute: '2-digit',
                    second: '2-digit',
                    hour12: false
                };
                const formatter = new Intl.DateTimeFormat('ru-RU', options);
                const parts = formatter.formatToParts(now);

                let result = {
                    date: '',
                    time: '',
                    weekday: '',
                    month: '',
                    day: '',
                    year: '',
                    full: ''
                };

                parts.forEach(part => {
                    if (part.type === 'weekday') result.weekday = part.value;
                    if (part.type === 'day') result.day = part.value;
                    if (part.type === 'month') result.month = part.value;
                    if (part.type === 'year') result.year = part.value;
                    if (part.type === 'hour' || part.type === 'minute' || part.type === 'second') {
                        result.time += part.value;
                        if (part.type === 'hour') result.time += ':';
                        if (part.type === 'minute') result.time += ':';
                    }
                });

                result.date = `${result.day} ${result.month} ${result.year}`;
                result.full = `${result.weekday}, ${result.date}, ${result.time}`;
                result.timestamp = now.toISOString();

                return result;
            } catch(e) {
                const now = new Date();
                return {
                    date: now.toLocaleDateString('ru-RU'),
                    time: now.toLocaleTimeString('ru-RU'),
                    weekday: now.toLocaleDateString('ru-RU', { weekday: 'long' }),
                    month: now.toLocaleDateString('ru-RU', { month: 'long' }),
                    day: now.getDate().toString(),
                    year: now.getFullYear().toString(),
                    full: now.toLocaleString('ru-RU'),
                    timestamp: now.toISOString()
                };
            }
        }

        function getTimeInfo(query) {
            const lowerQuery = query.toLowerCase();
            let detectedTimezone = 'Asia/Dushanbe';
            let detectedName = 'Душанбе';

            for (let [key, value] of Object.entries(timezones)) {
                if (lowerQuery.includes(key)) {
                    detectedTimezone = value.timezone;
                    detectedName = value.name;
                    break;
                }
            }

            const time = getCurrentTime(detectedTimezone);

            if (lowerQuery.includes('день') || lowerQuery.includes('дата') || lowerQuery.includes('сегодня') ||
                lowerQuery.includes('какой сегодня')) {
                return `📅 **Сегодня ${time.weekday}, ${time.date}**\n\n🕐 Текущее время: ${time.time}\n📍 ${detectedName}`;
            }

            if (lowerQuery.includes('время') || lowerQuery.includes('час') || lowerQuery.includes('сколько')) {
                return `🕐 **Текущее время в ${detectedName}:**\n\n⏰ ${time.time}\n📅 ${time.weekday}, ${time.date}`;
            }

            if (lowerQuery.includes('день недели') || lowerQuery.includes('какой день')) {
                return `📅 **Сегодня ${time.weekday}**\n\n📍 ${detectedName}\n📆 ${time.date}`;
            }

            return `🕐 **Информация о времени:**\n\n📍 ${detectedName}\n📅 ${time.full}`;
        }

        // ========================================
        // ПЕРЕВОДЫ
        // ========================================
        const translations = {
            ru: {
                welcome: 'Привет',
                friend: 'друг',
                help: 'Чем могу помочь тебе сегодня?',
                placeholder: 'Напиши сообщение...',
                search_placeholder: '🔍 Введи запрос для поиска...',
                image_placeholder: 'Опиши что нарисовать...',
                voice_placeholder: '🎤 Говорите...',
                no_history: 'Нет истории'
            },
            en: {
                welcome: 'Hello',
                friend: 'friend',
                help: 'How can I help you today?',
                placeholder: 'Type a message...',
                search_placeholder: '🔍 Enter search query...',
                image_placeholder: 'Describe what to draw...',
                voice_placeholder: '🎤 Speak...',
                no_history: 'No history'
            },
            tj: {
                welcome: 'Салом',
                friend: 'дӯст',
                help: 'Имрӯз чӣ тавр метавонам ба ту кӯмак кунам?',
                placeholder: 'Паём нависед...',
                search_placeholder: '🔍 Дархости ҷустуҷӯро ворид кунед...',
                image_placeholder: 'Чиро кашиданро тавсиф кунед...',
                voice_placeholder: '🎤 Гӯед...',
                no_history: 'Таърих нест'
            }
        };

        function t(key) {
            return translations[currentLanguage]?.[key] || translations.ru[key] || key;
        }

        // ========================================
        // РЕЖИМЫ
        // ========================================
        const modeMap = {
            friendly: '🧘 Дружелюбный',
            scientist: '🤓 Учёный',
            funny: '😂 Весёлый',
            brief: '⚡ Краткий'
        };

        const modeSystem = {
            friendly: 'Ты дружелюбный помощник. Отвечай тепло и с заботой.',
            scientist: 'Ты учёный. Отвечай точно и фактологично.',
            funny: 'Ты весёлый собеседник. Отвечай с юмором.',
            brief: 'Ты краткий помощник. Отвечай коротко и по делу.'
        };

        const CREATOR_INFO =
            `🌟 Меня создал **Ahunjanov Marufjon Севарвич** — один из главных директоров компании **Salomat AI**! 🎉 Он назвал компанию в честь имени своей бабушки — **Ahunjanova Salomathon Юсупович**! ❤️ Официальный сайт: salomat.ai Instagram: @salomat.ai`;

        // ========================================
        // ФУНКЦИИ
        // ========================================

        function copyText(text, btn) {
            navigator.clipboard.writeText(text).then(() => {
                btn.textContent = '✅';
                btn.classList.add('copied');
                setTimeout(() => {
                    btn.textContent = '📋';
                    btn.classList.remove('copied');
                }, 2000);
            }).catch(() => {
                const textarea = document.createElement('textarea');
                textarea.value = text;
                document.body.appendChild(textarea);
                textarea.select();
                document.execCommand('copy');
                document.body.removeChild(textarea);
                btn.textContent = '✅';
                btn.classList.add('copied');
                setTimeout(() => {
                    btn.textContent = '📋';
                    btn.classList.remove('copied');
                }, 2000);
            });
        }

        async function translateText(text, btn) {
            btn.textContent = '⏳';
            btn.classList.add('loading-action');
            btn.disabled = true;
            try {
                const res = await fetch('https://api.groq.com/openai/v1/chat/completions', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${API_KEY}` },
                    body: JSON.stringify({
                        model: MODEL,
                        messages: [
                            { role: 'system', content: 'Ты переводчик. Переведи на русский язык.' },
                            { role: 'user', content: text }
                        ],
                        max_tokens: 1000,
                        temperature: 0.3
                    })
                });
                const data = await res.json();
                if (data.choices?.[0]) {
                    addMessage('ai', `🌍 **Перевод:**\n\n${data.choices[0].message.content}`);
                    playNotification();
                }
            } catch(e) {
                addMessage('ai', '❌ Ошибка перевода.');
            }
            btn.textContent = '🌍';
            btn.classList.remove('loading-action');
            btn.disabled = false;
        }

        async function retellText(text, btn) {
            btn.textContent = '⏳';
            btn.classList.add('loading-action');
            btn.disabled = true;
            try {
                const res = await fetch('https://api.groq.com/openai/v1/chat/completions', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${API_KEY}` },
                    body: JSON.stringify({
                        model: MODEL,
                        messages: [
                            { role: 'system', content: 'Сделай краткий пересказ текста.' },
                            { role: 'user', content: text }
                        ],
                        max_tokens: 500,
                        temperature: 0.5
                    })
                });
                const data = await res.json();
                if (data.choices?.[0]) {
                    addMessage('ai', `🔄 **Пересказ:**\n\n${data.choices[0].message.content}`);
                    playNotification();
                }
            } catch(e) {
                addMessage('ai', '❌ Ошибка пересказа.');
            }
            btn.textContent = '🔄';
            btn.classList.remove('loading-action');
            btn.disabled = false;
        }

        async function explainText(text, btn) {
            btn.textContent = '⏳';
            btn.classList.add('loading-action');
            btn.disabled = true;
            try {
                const res = await fetch('https://api.groq.com/openai/v1/chat/completions', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${API_KEY}` },
                    body: JSON.stringify({
                        model: MODEL,
                        messages: [
                            { role: 'system', content: 'Объясни подробно и понятно.' },
                            { role: 'user', content: text }
                        ],
                        max_tokens: 800,
                        temperature: 0.7
                    })
                });
                const data = await res.json();
                if (data.choices?.[0]) {
                    addMessage('ai', `💡 **Объяснение:**\n\n${data.choices[0].message.content}`);
                    playNotification();
                }
            } catch(e) {
                addMessage('ai', '❌ Ошибка объяснения.');
            }
            btn.textContent = '💡';
            btn.classList.remove('loading-action');
            btn.disabled = false;
        }

        // ========================================
        // АНАЛИЗ ССЫЛОК
        // ========================================
        async function analyzeLink(url) {
            try {
                const response = await fetch(`https://api.allorigins.win/raw?url=${encodeURIComponent(url)}`);
                const html = await response.text();
                const titleMatch = html.match(/<title>(.*?)<\/title>/i);
                const title = titleMatch ? titleMatch[1] : 'Не удалось определить';
                const descMatch = html.match(/<meta\s+name=["']description["']\s+content=["'](.*?)["']/i);
                const description = descMatch ? descMatch[1] : 'Нет описания';
                const h1Match = html.match(/<h1[^>]*>(.*?)<\/h1>/i);
                const h1 = h1Match ? h1Match[1].replace(/<[^>]*>/g, '') : '';
                return {
                    success: true,
                    title: title,
                    description: description,
                    h1: h1,
                    url: url
                };
            } catch(e) {
                return { success: false, error: '❌ Не удалось проанализировать ссылку.' };
            }
        }

        async function analyzeAndAnswerLink(url) {
            const result = await analyzeLink(url);
            if (!result.success) return result.error;
            let response = `🔗 **Анализ ссылки:**\n\n`;
            response += `📌 **Заголовок:** ${result.title}\n\n`;
            if (result.h1) {
                response += `📝 **H1:** ${result.h1}\n\n`;
            }
            response += `📄 **Описание:** ${result.description}\n\n`;
            response += `🔗 **URL:** ${result.url}`;
            return response;
        }

        // ========================================
        // ВЕБ-СЕРФИНГ
        // ========================================
        async function webSurfing(query) {
            try {
                const wikiUrl =
                    `https://ru.wikipedia.org/w/api.php?action=query&list=search&srsearch=${encodeURIComponent(query)}&format=json&origin=*`;
                const wikiResponse = await fetch(wikiUrl);
                const wikiData = await wikiResponse.json();

                if (wikiData.query && wikiData.query.search && wikiData.query.search.length > 0) {
                    const results = wikiData.query.search.slice(0, 3);
                    let response = `🌐 **Результаты веб-серфинга:**\n\n`;
                    results.forEach((item, index) => {
                        response += `${index + 1}. **${item.title}**\n`;
                        response += `📝 ${item.snippet.replace(/<[^>]*>/g, '')}\n`;
                        response += `🔗 https://ru.wikipedia.org/wiki/${encodeURIComponent(item.title)}\n\n`;
                    });
                    return response;
                }
                return `🌐 **Поиск в интернете:**\n\n🔍 По запросу "${query}" ничего не найдено.`;
            } catch(e) {
                return '❌ Ошибка веб-серфинга.';
            }
        }

        // ========================================
        // ПОИСК
        // ========================================
        async function searchInternet(query) {
            try {
                const wikiUrl =
                    `https://ru.wikipedia.org/w/api.php?action=query&list=search&srsearch=${encodeURIComponent(query)}&format=json&origin=*`;
                const wikiResponse = await fetch(wikiUrl);
                const wikiData = await wikiResponse.json();

                if (wikiData.query && wikiData.query.search && wikiData.query.search.length > 0) {
                    const result = wikiData.query.search[0];
                    return {
                        success: true,
                        title: result.title,
                        description: result.snippet.replace(/<[^>]*>/g, '') + '...',
                        link: `https://ru.wikipedia.org/wiki/${encodeURIComponent(result.title)}`
                    };
                }

                const ddgUrl =
                    `https://api.duckduckgo.com/?q=${encodeURIComponent(query)}&format=json&no_html=1&skip_disambig=1`;
                const ddgResponse = await fetch(ddgUrl);
                const ddgData = await ddgResponse.json();

                if (ddgData.AbstractText) {
                    return {
                        success: true,
                        title: ddgData.Heading || query,
                        description: ddgData.AbstractText,
                        link: ddgData.AbstractURL || `https://duckduckgo.com/?q=${encodeURIComponent(query)}`
                    };
                }

                return { success: false, error: '❌ Информация не найдена.' };
            } catch(e) {
                return { success: false, error: '❌ Ошибка соединения.' };
            }
        }

        async function searchAndAnswer(query) {
            const result = await searchInternet(query);
            if (!result.success) return result.error;
            return `🔍 **Результат поиска:**\n\n📌 **${result.title}**\n\n📝 ${result.description}\n\n📎 [Источник](${result.link})`;
        }

        // ========================================
        // ЯЗЫК
        // ========================================
        function setLanguage(lang) {
            currentLanguage = lang;
            document.querySelectorAll('.lang-btn').forEach(btn => btn.classList.toggle('active', btn.dataset.lang === lang));
            localStorage.setItem('salomat_language', lang);
            updateUI();
        }

        function setFontSize(size) {
            document.documentElement.setAttribute('data-font', size);
            document.querySelectorAll('.font-btn').forEach(btn => btn.classList.toggle('active', btn.dataset.font === size));
            localStorage.setItem('salomat_font_size', size);
        }

        function toggleSound() {
            soundEnabled = !soundEnabled;
            document.getElementById('sound-switch').classList.toggle('active', soundEnabled);
            localStorage.setItem('salomat_sound_enabled', soundEnabled);
        }

        function playNotification() {
            if (!soundEnabled) return;
            try {
                const audioCtx = new(window.AudioContext || window.webkitAudioContext)();
                const oscillator = audioCtx.createOscillator();
                const gainNode = audioCtx.createGain();
                oscillator.connect(gainNode);
                gainNode.connect(audioCtx.destination);
                oscillator.frequency.value = 880;
                oscillator.type = 'sine';
                gainNode.gain.value = 0.1;
                oscillator.start();
                oscillator.stop(audioCtx.currentTime + 0.1);
            } catch(e) {}
        }

        function updateStats() {
            document.getElementById('total-messages').textContent = totalMessages;
            document.getElementById('total-chats').textContent = chatHistories.length;
            document.getElementById('current-mode-display').textContent = modeMap[currentMode];
        }

        function clearAllData() {
            if (confirm('Вы уверены? Это удалит все данные!')) {
                localStorage.clear();
                chatHistories = [];
                history = [];
                totalMessages = 0;
                localStorage.setItem('salomat_total_messages', '0');
                renderHistory();
                newChat();
                updateStats();
                alert('✅ Все данные очищены!');
            }
        }

        function deleteAllChats() {
            if (confirm('Удалить все чаты?')) {
                chatHistories = [];
                localStorage.setItem('salomat_histories', JSON.stringify(chatHistories));
                renderHistory();
                newChat();
                updateStats();
            }
        }

        function exportChat() {
            if (history.length === 0) {
                alert('❌ Нет сообщений для сохранения!');
                return;
            }
            let text = '=== Salomat AI Pro — Чат ===\n';
            text += `Дата: ${new Date().toLocaleString()}\n`;
            text += `Режим: ${modeMap[currentMode]}\n`;
            text += '===============================\n\n';
            history.forEach(msg => {
                const role = msg.role === 'user' ? '👤 Вы' : '🤖 Salomat AI';
                text += `${role}:\n${msg.content}\n\n`;
            });
            text += '===============================\n';
            text += 'Сохранено с Salomat AI Pro ❤️';

            const blob = new Blob([text], { type: 'text/plain;charset=utf-8' });
            const link = document.createElement('a');
            link.href = URL.createObjectURL(blob);
            link.download = `chat_${new Date().toISOString().slice(0, 10)}.txt`;
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
            URL.revokeObjectURL(link.href);
        }

        function setMode(mode) {
            currentMode = mode;
            document.querySelectorAll('.mode-btn').forEach(btn => btn.classList.toggle('active', btn.dataset.mode === mode));
            document.getElementById('mode-display').textContent = modeMap[mode];
            localStorage.setItem('salomat_mode', mode);
            updateUI();
        }

        const savedLang = localStorage.getItem('salomat_language');
        if (savedLang && translations[savedLang]) setLanguage(savedLang);

        const savedFont = localStorage.getItem('salomat_font_size');
        if (savedFont) setFontSize(savedFont);

        const savedSound = localStorage.getItem('salomat_sound_enabled');
        if (savedSound !== null) {
            soundEnabled = savedSound === 'true';
            if (!soundEnabled) document.getElementById('sound-switch').classList.remove('active');
        }

        const savedMode = localStorage.getItem('salomat_mode');
        if (savedMode && modeMap[savedMode]) setMode(savedMode);

        // ========================================
        // ФАЙЛЫ
        // ========================================
        function handleFileUpload(event) {
            const files = event.target.files;
            if (!files.length) return;

            const area = document.getElementById('file-preview-area');
            area.style.display = 'block';
            area.innerHTML = '';

            for (let file of files) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    const content = e.target.result;
                    uploadedFiles.push({ name: file.name, type: file.type, size: file.size, content: content, file: file });

                    const preview = document.createElement('div');
                    preview.className = 'file-preview';
                    preview.innerHTML = `<span>📎</span> ${file.name} (${(file.size / 1024).toFixed(1)}KB)`;
                    area.appendChild(preview);

                    if (file.type === 'text/plain' || file.name.endsWith('.txt')) {
                        const textContent = reader.result;
                        addMessage('user',
                            `📎 Загружен файл: ${file.name}\n\nСодержимое:\n${textContent.substring(0, 500)}${textContent.length > 500 ? '...' : ''}`
                            );
                        analyzeFileContent(textContent, file.name);
                    } else if (file.type.startsWith('image/')) {
                        addMessage('user', `📷 Загружено изображение: ${file.name}`);
                        analyzeImage(file);
                    } else {
                        addMessage('user', `📎 Загружен файл: ${file.name}`);
                        addMessage('ai', `📎 Файл "${file.name}" загружен.`);
                    }
                };
                if (file.type === 'text/plain' || file.name.endsWith('.txt')) {
                    reader.readAsText(file);
                } else if (file.type.startsWith('image/')) {
                    reader.readAsDataURL(file);
                } else {
                    reader.readAsArrayBuffer(file);
                }
            }
            event.target.value = '';
        }

        function analyzeFileContent(content, filename) {
            showTypingIndicator();
            const prompt = `Проанализируй файл: ${filename}\n${content.substring(0, 1000)}`;

            setTimeout(async () => {
                try {
                    const res = await fetch('https://api.groq.com/openai/v1/chat/completions', {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${API_KEY}` },
                        body: JSON.stringify({
                            model: MODEL,
                            messages: [
                                { role: 'system', content: 'Ты помощник. Дай краткое резюме файла.' },
                                { role: 'user', content: prompt }
                            ],
                            max_tokens: 300,
                            temperature: 0.7
                        })
                    });
                    const data = await res.json();
                    removeTypingIndicator();
                    if (data.choices?.[0]) {
                        addMessage('ai', `📄 **Анализ файла:**\n\n${data.choices[0].message.content}`);
                        playNotification();
                    }
                } catch(e) {
                    removeTypingIndicator();
                    addMessage('ai', '❌ Не удалось проанализировать файл.');
                }
            }, 300);
        }

        function analyzeImage(file) {
            showTypingIndicator();
            const reader = new FileReader();
            reader.onload = async function(e) {
                try {
                    const res = await fetch('https://api.groq.com/openai/v1/chat/completions', {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${API_KEY}` },
                        body: JSON.stringify({
                            model: MODEL,
                            messages: [
                                { role: 'system', content: 'Опиши что на изображении.' },
                                { role: 'user', content: `Опиши изображение "${file.name}"` }
                            ],
                            max_tokens: 200,
                            temperature: 0.7
                        })
                    });
                    const data = await res.json();
                    removeTypingIndicator();
                    if (data.choices?.[0]) {
                        addMessage('ai', `🖼️ **Описание изображения:**\n\n${data.choices[0].message.content}`);
                        playNotification();
                    }
                } catch(e) {
                    removeTypingIndicator();
                    addMessage('ai', '❌ Не удалось описать изображение.');
                }
            };
            reader.readAsDataURL(file);
        }

        // ========================================
        // ТЕМА
        // ========================================
        let currentTheme = localStorage.getItem('salomat_theme') || 'dark';

        function applyTheme(theme) {
            document.documentElement.setAttribute('data-theme', theme);
            const sw = document.getElementById('theme-switch');
            if (theme === 'dark') sw.classList.add('active');
            else sw.classList.remove('active');
            localStorage.setItem('salomat_theme', theme);
            currentTheme = theme;
        }

        function toggleTheme() {
            applyTheme(currentTheme === 'dark' ? 'light' : 'dark');
        }
        applyTheme(currentTheme);

        // ========================================
        // ГОЛОС
        // ========================================
        function initSpeechRecognition() {
            if (!('webkitSpeechRecognition' in window) && !('SpeechRecognition' in window)) {
                alert('❌ Ваш браузер не поддерживает голосовой ввод.');
                return false;
            }
            const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
            recognition = new SpeechRecognition();
            recognition.lang = 'ru-RU';
            recognition.continuous = false;
            recognition.interimResults = true;

            recognition.onstart = function() {
                isListening = true;
                micBtn.classList.add('listening');
                micBtn.innerHTML = '🔴 Слушаю...';
                inputEl.placeholder = '🎤 Говорите...';
            };

            recognition.onresult = function(event) {
                let finalText = '';
                for (let i = event.resultIndex; i < event.results.length; i++) {
                    if (event.results[i].isFinal) finalText += event.results[i][0].transcript;
                }
                if (finalText) {
                    inputEl.value = finalText;
                    inputEl.placeholder = 'Напиши сообщение...';
                    setTimeout(() => { if (inputEl.value.trim()) sendMessage(); }, 300);
                }
            };

            recognition.onerror = function() { stopListening(); };
            recognition.onend = function() { stopListening(); };
            return true;
        }

        function toggleMicrophone() {
            if (!recognition && !initSpeechRecognition()) return;
            if (isListening) stopListening();
            else startListening();
        }

        function startListening() {
            if (!recognition) return;
            try { recognition.start(); } catch(e) {}
        }

        function stopListening() {
            isListening = false;
            micBtn.classList.remove('listening');
            micBtn.innerHTML = '🎤 Голос';
            if (inputEl.placeholder === '🎤 Говорите...') {
                inputEl.placeholder = 'Напиши сообщение...';
            }
            if (recognition) try { recognition.stop(); } catch(e) {}
        }

        // ========================================
        // ТОГЛЫ
        // ========================================
        function toggleWebMode() {
            webMode = !webMode;
            const btn = document.getElementById('web-btn');
            btn.classList.toggle('active', webMode);
            if (webMode) {
                inputEl.placeholder = '🌐 Введи запрос для веб-серфинга...';
                searchMode = false;
                document.getElementById('search-btn').classList.remove('active');
                imgMode = false;
                document.getElementById('img-mode-btn').classList.remove('active');
            } else {
                inputEl.placeholder = 'Напиши сообщение...';
            }
        }

        // ========================================
        // ОСНОВНЫЕ ПЕРЕМЕННЫЕ
        // ========================================
        const messagesEl = document.getElementById('messages');
        const inputEl = document.getElementById('input');
        const sendBtn = document.getElementById('send-btn');
        const micBtn = document.getElementById('mic-btn');

        const savedSpeed = localStorage.getItem('salomat_print_speed');
        if (savedSpeed) {
            printSpeed = parseInt(savedSpeed);
            document.getElementById('speed-slider').value = printSpeed;
            document.getElementById('speed-label').textContent = printSpeed + 'ms';
        }

        const savedPrinting = localStorage.getItem('salomat_printing_enabled');
        if (savedPrinting !== null) {
            printingEnabled = savedPrinting === 'true';
            updatePrintSwitchUI();
        }

        if (userName) document.getElementById('greeting-name').textContent = userName;
        renderHistory();
        updateStats();
        updateUI();

        inputEl.addEventListener('input', () => {
            inputEl.style.height = 'auto';
            inputEl.style.height = Math.min(inputEl.scrollHeight, 120) + 'px';
        });
        inputEl.addEventListener('keydown', e => {
            if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault();
                sendMessage(); }
        });
        sendBtn.addEventListener('click', sendMessage);

        document.getElementById('speed-slider').addEventListener('input', function() {
            printSpeed = parseInt(this.value);
            document.getElementById('speed-label').textContent = printSpeed + 'ms';
            localStorage.setItem('salomat_print_speed', printSpeed);
        });

        function togglePrintingSwitch() {
            printingEnabled = !printingEnabled;
            updatePrintSwitchUI();
            localStorage.setItem('salomat_printing_enabled', printingEnabled);
        }

        function updatePrintSwitchUI() {
            const sw = document.getElementById('print-switch');
            if (printingEnabled) {
                sw.classList.add('active');
                document.getElementById('speed-row').style.display = 'block';
            } else {
                sw.classList.remove('active');
                document.getElementById('speed-row').style.display = 'none';
            }
        }

        function openSidebar() {
            document.getElementById('sidebar').classList.add('open');
            document.getElementById('overlay').classList.add('open');
        }

        function closeSidebar() {
            document.getElementById('sidebar').classList.remove('open');
            document.getElementById('overlay').classList.remove('open');
        }

        function openSettings() {
            closeSidebar();
            document.getElementById('name-input').value = userName;
            document.getElementById('settings-modal').classList.add('open');
            updatePrintSwitchUI();
            updateStats();
        }

        function closeSettings() {
            document.getElementById('settings-modal').classList.remove('open');
        }

        function saveSettings() {
            const name = document.getElementById('name-input').value.trim();
            if (name) {
                userName = name;
                localStorage.setItem('salomat_name', name);
                document.getElementById('greeting-name').textContent = name;
            }
            closeSettings();
            updateUI();
        }

        function toggleImgMode() {
            imgMode = !imgMode;
            document.getElementById('img-mode-btn').classList.toggle('active', imgMode);
            if (imgMode) {
                inputEl.placeholder = t('image_placeholder');
                searchMode = false;
                document.getElementById('search-btn').classList.remove('active');
                webMode = false;
                document.getElementById('web-btn').classList.remove('active');
            } else if (searchMode) {
                inputEl.placeholder = t('search_placeholder');
            } else if (webMode) {
                inputEl.placeholder = '🌐 Введи запрос для веб-серфинга...';
            } else {
                inputEl.placeholder = t('placeholder');
            }
        }

        function toggleVoice() {
            voiceEnabled = !voiceEnabled;
            document.getElementById('voice-mode-btn').classList.toggle('active', voiceEnabled);
        }

        function toggleSearchMode() {
            searchMode = !searchMode;
            document.getElementById('search-btn').classList.toggle('active', searchMode);
            if (searchMode) {
                inputEl.placeholder = t('search_placeholder');
                imgMode = false;
                document.getElementById('img-mode-btn').classList.remove('active');
                webMode = false;
                document.getElementById('web-btn').classList.remove('active');
            } else if (imgMode) {
                inputEl.placeholder = t('image_placeholder');
            } else if (webMode) {
                inputEl.placeholder = '🌐 Введи запрос для веб-серфинга...';
            } else {
                inputEl.placeholder = t('placeholder');
            }
        }

        function speak(text) {
            if (!voiceEnabled || !window.speechSynthesis) return;
            window.speechSynthesis.cancel();
            const utt = new SpeechSynthesisUtterance(text);
            utt.lang = 'ru-RU';
            utt.rate = 0.95;
            window.speechSynthesis.speak(utt);
        }

        function updateUI() {
            document.querySelector('.header-sub').textContent = modeMap[currentMode];
            if (document.getElementById('welcome')) {
                document.getElementById('greeting-name').textContent = userName || t('friend');
            }
            document.getElementById('mode-display').textContent = modeMap[currentMode];
        }

        // ========================================
        // РЕДАКТИРОВАНИЕ
        // ========================================
        function startEdit(row, text) {
            const bubble = row.querySelector('.bubble');
            const contentDiv = bubble.querySelector('.msg-content');

            const editBtn = bubble.querySelector('.edit-btn');
            if (editBtn) editBtn.style.display = 'none';

            const editForm = document.createElement('div');
            editForm.className = 'edit-mode';
            editForm.innerHTML = `
                <textarea rows="3">${text}</textarea>
                <div class="edit-actions">
                    <button class="save-edit">✅ Сохранить</button>
                    <button class="cancel-edit">❌ Отмена</button>
                </div>
            `;

            const textarea = editForm.querySelector('textarea');
            const saveBtn = editForm.querySelector('.save-edit');
            const cancelBtn = editForm.querySelector('.cancel-edit');

            if (contentDiv) contentDiv.style.display = 'none';
            bubble.appendChild(editForm);

            textarea.focus();
            textarea.setSelectionRange(textarea.value.length, textarea.value.length);

            saveBtn.onclick = () => {
                const newText = textarea.value.trim();
                if (!newText) {
                    alert('Сообщение не может быть пустым!');
                    return;
                }
                const index = history.findIndex(m => m.content === text && m.role === 'user');
                if (index !== -1) {
                    history[index].content = newText;
                }
                if (contentDiv) {
                    contentDiv.textContent = newText;
                    contentDiv.style.display = 'block';
                }
                editForm.remove();
                if (editBtn) editBtn.style.display = 'block';
                sendEditedMessage(newText);
            };

            cancelBtn.onclick = () => {
                if (contentDiv) contentDiv.style.display = 'block';
                editForm.remove();
                if (editBtn) editBtn.style.display = 'block';
            };

            textarea.addEventListener('keydown', (e) => {
                if (e.key === 'Enter' && e.shiftKey) { e.preventDefault();
                    saveBtn.click(); }
                if (e.key === 'Escape') { cancelBtn.click(); }
            });
        }

        async function sendEditedMessage(newText) {
            const userIndex = history.findIndex(m => m.content === newText && m.role === 'user');
            if (userIndex !== -1) {
                const toRemove = history.slice(userIndex + 1);
                history = history.slice(0, userIndex + 1);
                const rows = document.querySelectorAll('.msg-row');
                let found = false;
                for (let row of rows) {
                    if (row.classList.contains('user') && row.querySelector('.msg-content')?.textContent === newText) {
                        found = true;
                        continue;
                    }
                    if (found) {
                        row.remove();
                    }
                }
            }

            showTypingIndicator();
            const limitedHistory = history.slice(-8);

            try {
                const modeText = modeSystem[currentMode] || modeSystem.friendly;
                const res = await fetch('https://api.groq.com/openai/v1/chat/completions', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${API_KEY}` },
                    body: JSON.stringify({
                        model: MODEL,
                        messages: [
                            { role: 'system',
                                content: `Ты Salomat AI Pro — помощник! ${modeText} Отвечай структурированно. ${userName ? 'Пользователя зовут ' + userName : ''}`
                            },
                            ...limitedHistory
                        ],
                        max_tokens: 512,
                        temperature: 0.7
                    })
                });

                const data = await res.json();
                removeTypingIndicator();

                if (data.choices?.[0]) {
                    const reply = data.choices[0].message.content;
                    history.push({ role: 'assistant', content: reply });
                    const row = addMessage('ai', '', true, true);
                    await typeText(row.querySelector('.bubble'), reply, 12);
                    totalMessages += 2;
                    localStorage.setItem('salomat_total_messages', totalMessages);
                    playNotification();
                    if (voiceEnabled) {
                        const vBtn = document.createElement('button');
                        vBtn.className = 'voice-btn';
                        vBtn.innerHTML = '🔊 Озвучить';
                        vBtn.onclick = () => speak(reply);
                        row.querySelector('.bubble').appendChild(vBtn);
                        speak(reply.substring(0, 300));
                    }
                    saveCurrentChat();
                } else {
                    addMessage('ai', `❌ **Ошибка:** ${data.error?.message || 'Попробуй ещё раз!'}`);
                }
            } catch(e) {
                removeTypingIndicator();
                addMessage('ai', '⚠️ **Нет соединения с сервером.** Проверь интернет! 🙏');
            }
        }

        // ========================================
        // ЧАТ
        // ========================================
        function newChat() {
            if (history.length > 0) saveCurrentChat();
            history = [];
            uploadedFiles = [];
            currentChatId = Date.now();
            messagesEl.innerHTML = '';
            document.getElementById('file-preview-area').style.display = 'none';
            document.getElementById('file-preview-area').innerHTML = '';
            const w = document.createElement('div');
            w.className = 'welcome';
            w.id = 'welcome';
            w.innerHTML = `
            <div class="welcome-logo">S</div>
            <h2>Salomat AI Pro 🤖</h2>
            <div class="welcome-greeting">
              ${t('welcome')}, <strong id="greeting-name">${userName || t('friend')}</strong>! 👋<br>
              Я знаю всё о времени, датах и событиях в мире!
            </div>
            <div class="suggestions">
              <button class="suggestion-btn" onclick="sendSuggestion('Какой сейчас день?', this)">
                📅 Сегодня
                <span class="spinner"></span>
              </button>
              <button class="suggestion-btn" onclick="sendSuggestion('Который час в Душанбе?', this)">
                🕐 Время Душанбе
                <span class="spinner"></span>
              </button>
              <button class="suggestion-btn" onclick="sendSuggestion('Какое сегодня число в США?', this)">
                🌎 Время США
                <span class="spinner"></span>
              </button>
            </div>
          `;
            messagesEl.appendChild(w);
            closeSidebar();
            updateUI();
        }

        function saveCurrentChat() {
            if (!history.length) return;
            let title = generateChatTitle(history);
            if (!title || title.length < 2) title = history[0].content.substring(0, 30);
            const chat = { id: currentChatId || Date.now(), title: title, history: [...history] };
            const existingIndex = chatHistories.findIndex(c => c.id === chat.id);
            if (existingIndex !== -1) chatHistories[existingIndex] = chat;
            else chatHistories.unshift(chat);
            if (chatHistories.length > 50) chatHistories = chatHistories.slice(0, 50);
            localStorage.setItem('salomat_histories', JSON.stringify(chatHistories));
            renderHistory();
        }

        function generateChatTitle(history) {
            const userMessages = history.filter(m => m.role === 'user').slice(0, 2);
            if (!userMessages.length) return '';
            const fullText = userMessages.map(m => m.content).join(' ');
            const topics = {
                'день|дата|сегодня|время|час|душанбе|москва|сша|лондон': 'Время и даты',
                'перевод|translate|переведи': 'Перевод текста',
                'погода|дождь|солнце': 'Погода',
                'код|html|css|javascript|сайт': 'Программирование',
                'ник|free fire|игра': 'Игры',
                'рисунок|картинка|арт': 'Генерация',
                'поиск|найти|google|новости': 'Поиск',
                'ссылка|http|https|сайт|url': 'Анализ ссылок',
                'веб|серфинг|интернет': 'Веб-серфинг'
            };
            for (let [pattern, topic] of Object.entries(topics)) {
                if (new RegExp(pattern, 'i').test(fullText)) return topic;
            }
            return userMessages[0].content.substring(0, 30);
        }

        function renderHistory() {
            const list = document.getElementById('history-list');
            list.innerHTML = chatHistories.length ? '' :
                `<div style="padding:8px 12px;font-size:12px;color:var(--muted)">${t('no_history')}</div>`;
            chatHistories.forEach(chat => {
                const wrapper = document.createElement('div');
                wrapper.className = 'history-item-wrapper';
                wrapper.dataset.chatId = chat.id;
                const item = document.createElement('div');
                item.className = 'history-item';
                item.textContent = '💬 ' + chat.title;
                item.onclick = () => {
                    history = [...chat.history];
                    currentChatId = chat.id;
                    messagesEl.innerHTML = '';
                    chat.history.forEach(m => addMessage(m.role === 'user' ? 'user' : 'ai', m.content, false));
                    closeSidebar();
                };
                let longPressTimer;
                item.addEventListener('mousedown', () => {
                    longPressTimer = setTimeout(() => wrapper.classList.toggle('show-delete'), 500);
                });
                item.addEventListener('mouseup', () => clearTimeout(longPressTimer));
                item.addEventListener('mouseleave', () => clearTimeout(longPressTimer));
                item.addEventListener('touchstart', () => {
                    longPressTimer = setTimeout(() => wrapper.classList.toggle('show-delete'), 500);
                });
                item.addEventListener('touchend', () => clearTimeout(longPressTimer));
                item.addEventListener('touchmove', () => clearTimeout(longPressTimer));
                wrapper.appendChild(item);
                const deleteBtn = document.createElement('button');
                deleteBtn.className = 'delete-chat-btn';
                deleteBtn.textContent = '🗑️ Удалить';
                deleteBtn.onclick = (e) => { e.stopPropagation();
                    deleteChat(chat.id, wrapper); };
                wrapper.appendChild(deleteBtn);
                list.appendChild(wrapper);
            });
            updateStats();
        }

        function deleteChat(chatId, wrapper) {
            wrapper.classList.add('deleting');
            setTimeout(() => {
                chatHistories = chatHistories.filter(c => c.id !== chatId);
                localStorage.setItem('salomat_histories', JSON.stringify(chatHistories));
                renderHistory();
                updateStats();
            }, 300);
        }

        function sendSuggestion(text, btnElement) {
            if (isLoading) return;
            if (btnElement) btnElement.classList.add('loading');
            inputEl.value = text;
            setTimeout(() => {
                sendMessage();
                if (btnElement) btnElement.classList.remove('loading');
            }, 200);
        }

        function removeWelcome() {
            const w = document.getElementById('welcome');
            if (w) w.remove();
        }

        function showTypingIndicator() {
            removeWelcome();
            removeTypingIndicator();
            const row = document.createElement('div');
            row.className = 'msg-row ai';
            row.id = 'typing-row';
            const avatar = document.createElement('div');
            avatar.className = 'ai-avatar';
            avatar.textContent = 'S';
            const bubble = document.createElement('div');
            bubble.className = 'bubble';
            bubble.innerHTML = `<div class="typing-dots"><span></span><span></span><span></span></div>`;
            row.appendChild(avatar);
            row.appendChild(bubble);
            messagesEl.appendChild(row);
            messagesEl.scrollTop = messagesEl.scrollHeight;
            return row;
        }

        function removeTypingIndicator() {
            const t = document.getElementById('typing-row');
            if (t) t.remove();
        }

        function addMessage(role, text, animate = true, isPrinting = false) {
            removeWelcome();
            removeTypingIndicator();
            const row = document.createElement('div');
            row.className = `msg-row ${role}`;
            if (!animate) row.style.animation = 'none';

            if (role === 'ai') {
                const avatar = document.createElement('div');
                avatar.className = 'ai-avatar';
                avatar.textContent = 'S';
                const bubble = document.createElement('div');
                bubble.className = 'bubble';

                let formattedText = text;
                formattedText = formattedText.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>');
                formattedText = formattedText.replace(/\*(.*?)\*/g, '<em>$1</em>');
                formattedText = formattedText.replace(/`([^`]+)`/g, '<code>$1</code>');
                formattedText = formattedText.replace(/---/g, '<hr>');
                formattedText = formattedText.replace(/### (.*?)(?:\n|$)/g, '<h3>$1</h3>');
                formattedText = formattedText.replace(/## (.*?)(?:\n|$)/g, '<h2>$1</h2>');
                formattedText = formattedText.replace(/^# (.*?)(?:\n|$)/gm, '<h1>$1</h1>');
                formattedText = formattedText.replace(/^- (.*?)(?:\n|$)/gm, '<li>$1</li>');
                formattedText = formattedText.replace(/^> (.*?)(?:\n|$)/gm, '<blockquote>$1</blockquote>');
                formattedText = formattedText.replace(/\n\n/g, '</p><p>');
                formattedText = `<p>${formattedText}</p>`;
                formattedText = formattedText.replace(/<p><\/p>/g, '');

                if (isPrinting) {
                    bubble.textContent = '';
                } else {
                    bubble.innerHTML = formattedText;
                }

                const time = document.createElement('span');
                time.className = 'time';
                const now = new Date();
                time.textContent = now.getHours().toString().padStart(2, '0') + ':' + now.getMinutes().toString()
                    .padStart(2, '0');
                bubble.appendChild(time);

                if (!isPrinting) {
                    const actions = document.createElement('div');
                    actions.className = 'message-actions';

                    const copyBtn = document.createElement('button');
                    copyBtn.className = 'action-btn';
                    copyBtn.textContent = '📋';
                    copyBtn.title = 'Копировать';
                    copyBtn.onclick = () => copyText(text, copyBtn);
                    actions.appendChild(copyBtn);

                    const translateBtn = document.createElement('button');
                    translateBtn.className = 'action-btn';
                    translateBtn.textContent = '🌍';
                    translateBtn.title = 'Перевести';
                    translateBtn.onclick = () => translateText(text, translateBtn);
                    actions.appendChild(translateBtn);

                    const retellBtn = document.createElement('button');
                    retellBtn.className = 'action-btn';
                    retellBtn.textContent = '🔄';
                    retellBtn.title = 'Пересказать';
                    retellBtn.onclick = () => retellText(text, retellBtn);
                    actions.appendChild(retellBtn);

                    const explainBtn = document.createElement('button');
                    explainBtn.className = 'action-btn';
                    explainBtn.textContent = '💡';
                    explainBtn.title = 'Объяснить';
                    explainBtn.onclick = () => explainText(text, explainBtn);
                    actions.appendChild(explainBtn);

                    bubble.appendChild(actions);
                }

                if (voiceEnabled && !isPrinting) {
                    const vBtn = document.createElement('button');
                    vBtn.className = 'voice-btn';
                    vBtn.innerHTML = '🔊 Озвучить';
                    vBtn.onclick = () => speak(text);
                    bubble.appendChild(vBtn);
                }

                row.appendChild(avatar);
                row.appendChild(bubble);
                if (isPrinting) {
                    row.dataset.bubble = 'printing';
                    row.dataset.fullText = text;
                }
            } else {
                const bubble = document.createElement('div');
                bubble.className = 'bubble';

                const contentDiv = document.createElement('div');
                contentDiv.className = 'msg-content';
                contentDiv.textContent = text;
                bubble.appendChild(contentDiv);

                const editBtn = document.createElement('button');
                editBtn.className = 'edit-btn';
                editBtn.textContent = '✏️';
                editBtn.title = 'Редактировать';
                editBtn.onclick = () => startEdit(row, text);
                bubble.appendChild(editBtn);

                const time = document.createElement('span');
                time.className = 'time';
                const now = new Date();
                time.textContent = now.getHours().toString().padStart(2, '0') + ':' + now.getMinutes().toString()
                    .padStart(2, '0');
                bubble.appendChild(time);

                row.appendChild(bubble);
            }
            messagesEl.appendChild(row);
            messagesEl.scrollTop = messagesEl.scrollHeight;
            return row;
        }

        async function typeText(bubbleElement, text, speed = 12) {
            return new Promise((resolve) => {
                if (!printingEnabled || speed <= 0) {
                    let formattedText = text;
                    formattedText = formattedText.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>');
                    formattedText = formattedText.replace(/\*(.*?)\*/g, '<em>$1</em>');
                    formattedText = formattedText.replace(/`([^`]+)`/g, '<code>$1</code>');
                    formattedText = formattedText.replace(/---/g, '<hr>');
                    formattedText = formattedText.replace(/### (.*?)(?:\n|$)/g, '<h3>$1</h3>');
                    formattedText = formattedText.replace(/## (.*?)(?:\n|$)/g, '<h2>$1</h2>');
                    formattedText = formattedText.replace(/^# (.*?)(?:\n|$)/gm, '<h1>$1</h1>');
                    formattedText = formattedText.replace(/^- (.*?)(?:\n|$)/gm, '<li>$1</li>');
                    formattedText = formattedText.replace(/^> (.*?)(?:\n|$)/gm, '<blockquote>$1</blockquote>');
                    formattedText = formattedText.replace(/\n\n/g, '</p><p>');
                    formattedText = `<p>${formattedText}</p>`;
                    formattedText = formattedText.replace(/<p><\/p>/g, '');

                    bubbleElement.innerHTML = formattedText;
                    const time = document.createElement('span');
                    time.className = 'time';
                    const now = new Date();
                    time.textContent = now.getHours().toString().padStart(2, '0') + ':' + now.getMinutes().toString()
                        .padStart(2, '0');
                    bubbleElement.appendChild(time);

                    const actions = document.createElement('div');
                    actions.className = 'message-actions';

                    const copyBtn = document.createElement('button');
                    copyBtn.className = 'action-btn';
                    copyBtn.textContent = '📋';
                    copyBtn.title = 'Копировать';
                    copyBtn.onclick = () => copyText(text, copyBtn);
                    actions.appendChild(copyBtn);

                    const translateBtn = document.createElement('button');
                    translateBtn.className = 'action-btn';
                    translateBtn.textContent = '🌍';
                    translateBtn.title = 'Перевести';
                    translateBtn.onclick = () => translateText(text, translateBtn);
                    actions.appendChild(translateBtn);

                    const retellBtn = document.createElement('button');
                    retellBtn.className = 'action-btn';
                    retellBtn.textContent = '🔄';
                    retellBtn.title = 'Пересказать';
                    retellBtn.onclick = () => retellText(text, retellBtn);
                    actions.appendChild(retellBtn);

                    const explainBtn = document.createElement('button');
                    explainBtn.className = 'action-btn';
                    explainBtn.textContent = '💡';
                    explainBtn.title = 'Объяснить';
                    explainBtn.onclick = () => explainText(text, explainBtn);
                    actions.appendChild(explainBtn);

                    bubbleElement.appendChild(actions);
                    resolve();
                    return;
                }
                let index = 0;
                const chars = text.split('');
                const cursor = document.createElement('span');
                cursor.className = 'typing-cursor';
                bubbleElement.appendChild(cursor);

                function typeNextChar() {
                    if (index >= chars.length) {
                        if (cursor.parentNode) cursor.remove();
                        let formattedText = text;
                        formattedText = formattedText.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>');
                        formattedText = formattedText.replace(/\*(.*?)\*/g, '<em>$1</em>');
                        formattedText = formattedText.replace(/`([^`]+)`/g, '<code>$1</code>');
                        formattedText = formattedText.replace(/---/g, '<hr>');
                        formattedText = formattedText.replace(/### (.*?)(?:\n|$)/g, '<h3>$1</h3>');
                        formattedText = formattedText.replace(/## (.*?)(?:\n|$)/g, '<h2>$1</h2>');
                        formattedText = formattedText.replace(/^# (.*?)(?:\n|$)/gm, '<h1>$1</h1>');
                        formattedText = formattedText.replace(/^- (.*?)(?:\n|$)/gm, '<li>$1</li>');
                        formattedText = formattedText.replace(/^> (.*?)(?:\n|$)/gm, '<blockquote>$1</blockquote>');
                        formattedText = formattedText.replace(/\n\n/g, '</p><p>');
                        formattedText = `<p>${formattedText}</p>`;
                        formattedText = formattedText.replace(/<p><\/p>/g, '');

                        bubbleElement.innerHTML = formattedText;
                        const time = document.createElement('span');
                        time.className = 'time';
                        const now = new Date();
                        time.textContent = now.getHours().toString().padStart(2, '0') + ':' + now.getMinutes().toString()
                            .padStart(2, '0');
                        bubbleElement.appendChild(time);

                        const actions = document.createElement('div');
                        actions.className = 'message-actions';

                        const copyBtn = document.createElement('button');
                        copyBtn.className = 'action-btn';
                        copyBtn.textContent = '📋';
                        copyBtn.title = 'Копировать';
                        copyBtn.onclick = () => copyText(text, copyBtn);
                        actions.appendChild(copyBtn);

                        const translateBtn = document.createElement('button');
                        translateBtn.className = 'action-btn';
                        translateBtn.textContent = '🌍';
                        translateBtn.title = 'Перевести';
                        translateBtn.onclick = () => translateText(text, translateBtn);
                        actions.appendChild(translateBtn);

                        const retellBtn = document.createElement('button');
                        retellBtn.className = 'action-btn';
                        retellBtn.textContent = '🔄';
                        retellBtn.title = 'Пересказать';
                        retellBtn.onclick = () => retellText(text, retellBtn);
                        actions.appendChild(retellBtn);

                        const explainBtn = document.createElement('button');
                        explainBtn.className = 'action-btn';
                        explainBtn.textContent = '💡';
                        explainBtn.title = 'Объяснить';
                        explainBtn.onclick = () => explainText(text, explainBtn);
                        actions.appendChild(explainBtn);

                        bubbleElement.appendChild(actions);
                        resolve();
                        return;
                    }
                    const textNode = document.createTextNode(chars[index]);
                    bubbleElement.insertBefore(textNode, cursor);
                    index++;
                    messagesEl.scrollTop = messagesEl.scrollHeight;
                    setTimeout(typeNextChar, Math.max(3, speed));
                }
                typeNextChar();
            });
        }

        function addImageMessage(prompt, imgUrl) {
            removeWelcome();
            removeTypingIndicator();
            const row = document.createElement('div');
            row.className = 'msg-row ai';
            const avatar = document.createElement('div');
            avatar.className = 'ai-avatar';
            avatar.textContent = 'S';
            const bubble = document.createElement('div');
            bubble.className = 'bubble';
            bubble.innerHTML = `🎨 **Вот что я нарисовал:**\n`;
            const img = document.createElement('img');
            img.className = 'generated-img';
            img.src = imgUrl;
            img.alt = prompt;
            img.onerror = () => { bubble.textContent = '❌ Не удалось загрузить картинку.'; };
            bubble.appendChild(img);
            const time = document.createElement('span');
            time.className = 'time';
            const now = new Date();
            time.textContent = now.getHours().toString().padStart(2, '0') + ':' + now.getMinutes().toString().padStart(2,
                '0');
            bubble.appendChild(time);

            const actions = document.createElement('div');
            actions.className = 'message-actions';

            const copyBtn = document.createElement('button');
            copyBtn.className = 'action-btn';
            copyBtn.textContent = '📋';
            copyBtn.title = 'Копировать';
            copyBtn.onclick = () => copyText(prompt, copyBtn);
            actions.appendChild(copyBtn);

            const translateBtn = document.createElement('button');
            translateBtn.className = 'action-btn';
            translateBtn.textContent = '🌍';
            translateBtn.title = 'Перевести';
            translateBtn.onclick = () => translateText(prompt, translateBtn);
            actions.appendChild(translateBtn);

            bubble.appendChild(actions);

            row.appendChild(avatar);
            row.appendChild(bubble);
            messagesEl.appendChild(row);
            messagesEl.scrollTop = messagesEl.scrollHeight;
        }

        async function generateImage(prompt) {
            const enhancedPrompt = encodeURIComponent(prompt + ', high quality, detailed, beautiful');
            const styles = ['realistic', 'anime', 'digital-art', 'cinematic'];
            const randomStyle = styles[Math.floor(Math.random() * styles.length)];
            return `https://image.pollinations.ai/prompt/${enhancedPrompt}?width=1024&height=1024&nologo=true&seed=${Date.now()}&enhance=true&style=${randomStyle}`;
        }

        // ========================================
        // ГЛАВНАЯ ФУНКЦИЯ
        // ========================================
        async function sendMessage() {
            const text = inputEl.value.trim();
            if ((!text && uploadedFiles.length === 0) || isLoading) return;

            if (!currentChatId) currentChatId = Date.now();

            isLoading = true;
            sendBtn.disabled = true;
            if (text) {
                inputEl.value = '';
                inputEl.style.height = 'auto';
                addMessage('user', text);
                history.push({ role: 'user', content: text });
            }
            showTypingIndicator();

            // ВРЕМЯ
            if (text && (text.toLowerCase().includes('день') || text.toLowerCase().includes('дата') ||
                    text.toLowerCase().includes('время') || text.toLowerCase().includes('час') ||
                    text.toLowerCase().includes('сегодня') || text.toLowerCase().includes('какой день') ||
                    text.toLowerCase().includes('число') || text.toLowerCase().includes('который час') ||
                    text.toLowerCase().includes('душанбе') || text.toLowerCase().includes('москва') ||
                    text.toLowerCase().includes('сша') || text.toLowerCase().includes('лондон') ||
                    text.toLowerCase().includes('нью-йорк'))) {

                const timeInfo = getTimeInfo(text);
                removeTypingIndicator();
                history.push({ role: 'assistant', content: timeInfo });
                const row = addMessage('ai', '', true, true);
                await typeText(row.querySelector('.bubble'), timeInfo, 12);
                totalMessages += 2;
                localStorage.setItem('salomat_total_messages', totalMessages);
                playNotification();
                saveCurrentChat();
                isLoading = false;
                sendBtn.disabled = false;
                return;
            }

            // ВЕБ-СЕРФИНГ
            if (webMode && text) {
                try {
                    const webResult = await webSurfing(text);
                    removeTypingIndicator();
                    history.push({ role: 'assistant', content: webResult });
                    const row = addMessage('ai', '', true, true);
                    await typeText(row.querySelector('.bubble'), webResult, 12);
                    totalMessages += 2;
                    localStorage.setItem('salomat_total_messages', totalMessages);
                    playNotification();
                    saveCurrentChat();
                } catch(e) {
                    removeTypingIndicator();
                    history.push({ role: 'assistant', content: '❌ Ошибка веб-серфинга.' });
                    addMessage('ai', '❌ Ошибка веб-серфинга.');
                }
                isLoading = false;
                sendBtn.disabled = false;
                return;
            }

            // ССЫЛКИ
            const urlPattern = /https?:\/\/[^\s]+/g;
            const urls = text ? text.match(urlPattern) : [];
            if (text && urls && urls.length > 0 && !searchMode && !imgMode && !webMode) {
                try {
                    const linkResult = await analyzeAndAnswerLink(urls[0]);
                    removeTypingIndicator();
                    history.push({ role: 'assistant', content: linkResult });
                    const row = addMessage('ai', '', true, true);
                    await typeText(row.querySelector('.bubble'), linkResult, 12);
                    totalMessages += 2;
                    localStorage.setItem('salomat_total_messages', totalMessages);
                    playNotification();
                    saveCurrentChat();
                } catch(e) {
                    removeTypingIndicator();
                    history.push({ role: 'assistant', content: '❌ Ошибка анализа ссылки.' });
                    addMessage('ai', '❌ Ошибка анализа ссылки.');
                }
                isLoading = false;
                sendBtn.disabled = false;
                return;
            }

            // ПОИСК
            if (searchMode && text) {
                try {
                    const searchResult = await searchAndAnswer(text);
                    removeTypingIndicator();
                    history.push({ role: 'assistant', content: searchResult });
                    const row = addMessage('ai', '', true, true);
                    await typeText(row.querySelector('.bubble'), searchResult, 12);
                    totalMessages += 2;
                    localStorage.setItem('salomat_total_messages', totalMessages);
                    playNotification();
                    saveCurrentChat();
                } catch(e) {
                    removeTypingIndicator();
                    history.push({ role: 'assistant', content: '❌ Ошибка поиска.' });
                    addMessage('ai', '❌ Ошибка поиска.');
                }
                isLoading = false;
                sendBtn.disabled = false;
                return;
            }

            // АВТО-ПОИСК
            if (text && (text.toLowerCase().includes('найди') || text.toLowerCase().includes('поищи') ||
                    text.toLowerCase().includes('найти') || text.toLowerCase().includes('поиск') ||
                    text.toLowerCase().includes('погода') || text.toLowerCase().includes('новости'))) {
                try {
                    const searchResult = await searchAndAnswer(text);
                    removeTypingIndicator();
                    history.push({ role: 'assistant', content: searchResult });
                    const row = addMessage('ai', '', true, true);
                    await typeText(row.querySelector('.bubble'), searchResult, 12);
                    totalMessages += 2;
                    localStorage.setItem('salomat_total_messages', totalMessages);
                    playNotification();
                    saveCurrentChat();
                } catch(e) {
                    removeTypingIndicator();
                    history.push({ role: 'assistant', content: '❌ Ошибка поиска.' });
                    addMessage('ai', '❌ Ошибка поиска.');
                }
                isLoading = false;
                sendBtn.disabled = false;
                return;
            }

            // ГЕНЕРАЦИЯ
            if (imgMode && text) {
                try {
                    removeTypingIndicator();
                    const imgUrl = await generateImage(text);
                    addImageMessage(text, imgUrl);
                    history.push({ role: 'assistant', content: '🎨 Сгенерировал картинку' });
                    totalMessages += 2;
                    localStorage.setItem('salomat_total_messages', totalMessages);
                    playNotification();
                    saveCurrentChat();
                } catch(e) {
                    removeTypingIndicator();
                    history.push({ role: 'assistant', content: '❌ Ошибка генерации картинки.' });
                    addMessage('ai', '❌ Ошибка генерации картинки.');
                }
                isLoading = false;
                sendBtn.disabled = false;
                return;
            }

            // СОЗДАТЕЛЬ
            if (text && (text.toLowerCase().includes('кто тебя создал') || text.toLowerCase().includes('кто создал') ||
                    text.toLowerCase().includes('создатель'))) {
                removeTypingIndicator();
                history.push({ role: 'assistant', content: CREATOR_INFO });
                const row = addMessage('ai', '', true, true);
                await typeText(row.querySelector('.bubble'), CREATOR_INFO, 12);
                totalMessages += 2;
                localStorage.setItem('salomat_total_messages', totalMessages);
                playNotification();
                if (voiceEnabled) speak(CREATOR_INFO.substring(0, 300));
                saveCurrentChat();
                isLoading = false;
                sendBtn.disabled = false;
                return;
            }

            // ОБЫЧНЫЙ ОТВЕТ
            const limitedHistory = history.slice(-8);

            try {
                const modeText = modeSystem[currentMode] || modeSystem.friendly;
                const res = await fetch('https://api.groq.com/openai/v1/chat/completions', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${API_KEY}` },
                    body: JSON.stringify({
                        model: MODEL,
                        messages: [
                            { role: 'system',
                                content: `Ты Salomat AI Pro — помощник! ${modeText} Отвечай структурированно. ${userName ? 'Пользователя зовут ' + userName : ''}`
                            },
                            ...limitedHistory
                        ],
                        max_tokens: 512,
                        temperature: 0.7
                    })
                });

                const data = await res.json();
                removeTypingIndicator();

                if (data.choices?.[0]) {
                    const reply = data.choices[0].message.content;
                    history.push({ role: 'assistant', content: reply });
                    const row = addMessage('ai', '', true, true);
                    await typeText(row.querySelector('.bubble'), reply, 12);
                    totalMessages += 2;
                    localStorage.setItem('salomat_total_messages', totalMessages);
                    playNotification();
                    if (voiceEnabled) {
                        const vBtn = document.createElement('button');
                        vBtn.className = 'voice-btn';
                        vBtn.innerHTML = '🔊 Озвучить';
                        vBtn.onclick = () => speak(reply);
                        row.querySelector('.bubble').appendChild(vBtn);
                        speak(reply.substring(0, 300));
                    }
                    saveCurrentChat();
                } else {
                    addMessage('ai', `❌ **Ошибка:** ${data.error?.message || 'Попробуй ещё раз!'}`);
                }
            } catch(e) {
                removeTypingIndicator();
                addMessage('ai', '⚠️ **Нет соединения с сервером.** Проверь интернет! 🙏');
            }

            isLoading = false;
            sendBtn.disabled = false;
            inputEl.focus();
        }

        // Инициализация
        updateUI();
    </script>
</body>
</html>
