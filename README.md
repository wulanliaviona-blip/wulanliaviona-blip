<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 200" width="100%" height="200">
  <defs>
    <linearGradient id="sky" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#0D1117"/>
      <stop offset="1" stop-color="#0b2a3a"/>
    </linearGradient>
  </defs>
  <rect width="900" height="200" rx="12" fill="url(#sky)"/>

  <g fill="#fff">
    <circle cx="80" cy="30" r="1.5"><animate attributeName="opacity" values="0.2;1;0.2" dur="2s" repeatCount="indefinite"/></circle>
    <circle cx="250" cy="55" r="1.2"><animate attributeName="opacity" values="1;0.2;1" dur="3s" repeatCount="indefinite"/></circle>
    <circle cx="430" cy="25" r="1.5"><animate attributeName="opacity" values="0.3;1;0.3" dur="2.5s" repeatCount="indefinite"/></circle>
    <circle cx="640" cy="45" r="1.3"><animate attributeName="opacity" values="1;0.2;1" dur="2.2s" repeatCount="indefinite"/></circle>
    <circle cx="820" cy="28" r="1.6"><animate attributeName="opacity" values="0.2;1;0.2" dur="3.2s" repeatCount="indefinite"/></circle>
  </g>

  <g fill="#ffffff" opacity="0.12">
    <g>
      <ellipse cx="0" cy="150" rx="55" ry="14"/><ellipse cx="30" cy="142" rx="35" ry="12"/>
      <animateTransform attributeName="transform" type="translate" from="950 0" to="-150 0" dur="22s" repeatCount="indefinite"/>
    </g>
    <g>
      <ellipse cx="0" cy="60" rx="45" ry="11"/><ellipse cx="25" cy="53" rx="28" ry="10"/>
      <animateTransform attributeName="transform" type="translate" from="950 0" to="-150 0" dur="30s" begin="-12s" repeatCount="indefinite"/>
    </g>
  </g>

  <path id="route" d="M-40,130 C 150,40 330,170 520,95 S 800,60 950,100" fill="none" stroke="#00D9F5" stroke-width="2" stroke-dasharray="6 10" opacity="0.35">
    <animate attributeName="stroke-dashoffset" from="0" to="-64" dur="2s" repeatCount="indefinite"/>
  </path>

  <g>
    <g transform="scale(1.4)">
      <path d="M-20,0 L8,-4 L24,0 L8,4 Z" fill="#00F5A0"/>
      <path d="M-4,0 L-14,-15 L-8,-15 L6,-3 Z" fill="#00D9F5"/>
      <path d="M-4,0 L-14,15 L-8,15 L6,3 Z" fill="#00D9F5"/>
      <path d="M-20,0 L-27,-7 L-22,-7 L-14,-1 Z" fill="#00D9F5"/>
      <path d="M-20,0 L-27,7 L-22,7 L-14,1 Z" fill="#00D9F5"/>
    </g>
    <animateMotion dur="9s" repeatCount="indefinite" rotate="auto">
      <mpath href="#route"/>
    </animateMotion>
  </g>
</svg>
