<h1><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Page%20with%20Curl.png" alt="Page with Curl" width="50" height="50" /> Resume AI Screener (Multimodal LLM) - n8n Workflow</h1>

<p>This workflow evaluates a candidate’s resume (PDF) using a vision-capable LLM like <strong>Google Gemini</strong>. 
It helps detect hidden prompts in resumes used to manipulate AI-based ATS (Applicant Tracking Systems), ensuring fair, human-like screening.</p>

<h2>Workflow Overview</h2>

<ol>
  <li><strong>Trigger:</strong> Manually initiated by the user.</li>
  <li><strong>Download Resume:</strong> Fetches a PDF file from Google Drive.</li>
  <li><strong>PDF to Image Conversion:</strong> Converts the PDF to a single high-resolution image using <a href="https://github.com/Stirling-Tools/Stirling-PDF" target="_blank">Stirling PDF</a>.</li>
  <li><strong>Resize Image:</strong> Scales down the image to optimize processing speed for LLM input.</li>
  <li><strong>Analyze with Gemini:</strong> A multimodal LLM assesses whether the candidate is qualified for a specific role (e.g., plumber).</li>
  <li><strong>Structured Output:</strong> Output is parsed into structured JSON to identify qualification.</li>
  <li><strong>Decision Node:</strong> An IF check decides whether the candidate proceeds to the next stage.</li>
</ol>

<h2>Why Multimodal LLM?</h2>

<p>Traditional resume parsers miss hidden prompt injections. This workflow analyzes the actual <strong>visual representation</strong> of the resume,
ensuring what’s seen is what’s screened. It mimics a human reviewer’s approach using image + text input.</p>

<h2>Technologies Used</h2>

<ul>
  <li><strong>n8n</strong> - Low-code automation platform</li>
  <li><strong>Google Gemini 1.5 Pro</strong> - Multimodal vision-language model</li>
  <li><strong>Stirling PDF</strong> - Open-source PDF-to-image converter</li>
  <li><strong>LangChain</strong> - For chaining prompts and structured parsing</li>
  <li><strong>Google Drive</strong> - Source of candidate resumes</li>
</ul>

<h2>⚙️ Customization Ideas</h2>

<ul>
  <li>Change target job role in Gemini prompt (e.g., from <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/People%20with%20professions/Man%20Factory%20Worker%20Light%20Skin%20Tone.png" alt="Man Factory Worker Light Skin Tone" width="50" height="50" />“Welder” to <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/People%20with%20professions/Man%20Technologist%20Light%20Skin%20Tone.png" alt="Man Technologist Light Skin Tone" width="50" height="50" />“Frontend Developer”)</li>
  <li>Use a different input source: email, Dropbox, webhook</li>
  <li>Add next steps like: send email, update database, notify Slack</li>
</ul>

<h2>Caveats</h2>

<ul>
  <li>Stirling PDF used here is a <strong>public instance</strong> — avoid sending real resumes unless you self-host it.</li>
  <li>Make sure to format images clearly for Gemini to analyze effectively.</li>
</ul>

<h2>Output</h2>

<p>Gemini returns structured JSON like:</p>

<pre><code>{
  "is_qualified": true,
  "reason": "Has relevant plumbing certifications and 5+ years of experience"
}
</code></pre>

<h2><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/People%20with%20professions/Detective%20Medium-Light%20Skin%20Tone.png" alt="Detective Medium-Light Skin Tone" width="50" height="50" /> Next Steps</h2>

<p>If <code>is_qualified == true</code>, proceed to stage 2. Otherwise, reject or flag for manual review.</p>

