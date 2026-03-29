# Smart Plug AI: Paano ba ito gumagana? (Taglish Guide na po ito)

For Devs, heto ang simple at step-by-step na paliwanag kung paano natin ginawang "smart" ang plug na ito gamit ang React at Gemini AI.

---

## 1. Statistical Pattern Check (Ang "Normal" Baseline)
Ang the first role  ng AI ay alamin kung ano ang "normal" na konsumo ng kuryente.

*   **Calculation**: Kinukuha ng app ang data mo for the last 7 to 30 days. Mula doon po , tinitingnan ni Gemini kung ano ang average watts o current mo bawat oras o araw.
*   **The 150% Rule**: Kapag ang kuryente ay biglang tumaas ng higit sa **150-200%** ng iyong average at tumagal ito ng **10 minutes**, automatic na mag-tri-trigger ang alert.
    *   *Ano ang ibig sabihin ng 150%?* Ibig sabihin nito ay 1.5 times na mas mataas sa normal. Halimbawa, kung ang normal (average) ng Electric Fan mo ay **50 Watts**, ang 150% nito ay **75 Watts**. Kapag lumampas sa 75 Watts ang fan, alam ng AI na may mali kasi "overloaded" na ito para sa isang fan. Kung Aircon naman na **1000 Watts** ang normal, ang 150% ay **1500 Watts**. Flexible ang AI base sa kung ano ang nakasaksak.
*   **UI Feedback**: Sa dashboard, makikita mo ang alert na *"Unusual high draw pattern detected"*. Ang graph mismo ay magkakaroon ng **red highlight** sa part na may anomaly para madali mong makita kung kailan nangyari ang spike.

---

## 2. Simple Sequence Detection (Pag-detect ng Delikadong Pattern)
Hindi lang basta mataas na watts ang tinitingnan natin. Tinitingnan din nat iyan ang "sequence" o galaw ng kuryente sa huling ilang minuto po.

*   **Rising Current**: Kung ang current (Amps) ay tuloy-tuloy na tumataas sa loob ng 10+ minutes nang hindi nag-sa-stabilize, sign ito ng **possible overload**.
*   **Fault Spikes**: Kung may mga spikes na paulit-ulit bawat **20-60 minutes**, ito yung tinatawag nating "Fault pattern". Maaaring may sira ang appliance o maluwag ang wiring.
*   **AI Advice**: Imbes na chart lang, magpapakita ang app ng **text alert + recommendation**. Halimbawa: *"Fault pattern detected. Check appliance or shut off for safety."*

---

## 3. Long-Term Learning (7-30 Days Memory)
Ito yung part na "natututo" ang AI sa lifestyle mo o sa gamit mong appliance.

*   **Gemini Learning**: Pagkalipas ng 7-30 days, alam na ni Gemini na, halimbawa, ang ref mo ay may "short bursts" bawat 30 minutes. Hindi na niya ito ituturing na "fault" kasi alam niyang normal cycle ito ng compressor.
*   **Daily Pattern Match**: Daily, bibigyan ka ng AI ng score. Example po: *"Pattern match: 85% normal"*. Kung bumaba ito, sasabihan ka niya: *"Abnormal pattern today – inspect plug."*
*   **Percentage & Explanation**: Hindi lang basta number; magpapaliwanag din ang AI kung bakit iyon ang score mo (like., *"Current draw is slightly higher than your 30-day average"*).

---

## 4. Risk Scoring (Low, Medium, High)
Base sa lahat ng patterns na nakikita ni Gemini, magbibigay siya ng final **Risk Score**:

*   **LOW**: Normal ang lahat.
*   **MEDIUM**: May nakitang paulit-ulit na overload sa nakalipas na mga araw. Senyales ito na dapat mo nang bawasan ang nakasaksak.
*   **HIGH**: Critical! Dito na papasok yung **Auto-Kill** ng relay para hindi tuluyang masunog ang appliance o ang outlet.

---

## 5. Bakit pasok lahat ito sa code natin?
Lahat ng rules na ito ay nakasulat sa ating **AI Prompt** sa `gemini.ts`. Ipinapadala natin ang historical data (mula sa `device_profiles` table) at ang latest logs (mula sa `power_logs` table) kay Gemini. Si Gemini na ang bahalang mag-analyze gamit ang rules na ibinigay natin sa kanya.

*Prepared for the Smart Plug AI Project Portfolio.

---

## 6. Step-by-Step React JS Implementation (for devs)

Kung gusto mong i-recreate ito, heto ang mga kailangang gawin step-by-step:

### Step 1: I-setup ang iyong React Project
Gumamit ng Vite para mabilis at modern ang setup. I-install ang mga kailangang libraries:
```bash
npm create vite@latest my-smart-plug -- --template react-ts
npm install @supabase/supabase-js @google/generative-ai recharts lucide-react
```

### Step 2: I-connect ang Supabase (Ang Database)
Gumawa ng `supabase.ts` file para sa koneksyon. Dito natin kukunin ang real-time data mula sa ESP32.
```javascript
import { createClient } from '@supabase/supabase-js';
export const supabase = createClient(URL, ANON_KEY);
```

### Step 3: I-setup ang Gemini AI (Ang Brain)
Gumawa ng `gemini.ts` file. Dito natin ilalagay ang "Rules" para sa AI. 
*   **Tip**: Siguraduhin na ang prompt ay humihingi ng **JSON format** para madaling basahin ng React app ang result (Risk Level, Analysis, Recommendation).

### Step 4: Pagkuha ng Data (Fetching)
Sa iyong main `App.tsx`, gumamit ng `useEffect` para kumuha ng logs bawat 10-30 seconds.
```javascript
const fetchData = async () => {
  const { data } = await supabase.from('power_logs').select('*').limit(1000);
  setLogs(data);
};
```

### Step 5: I-send ang Data sa AI
Kapag may data na, i-trigger ang function para ipadala ito kay Gemini. 
*   **Important**: Isama mo sa prompt ang "Learned Average" para alam ng AI kung ano ang normal para sa plug na iyon.

### Step 6: I-display ang Result sa Dashboard
Gamitin ang **Recharts** para sa graph at **Lucide Icons** para sa alerts.
*   **Red Highlight**: Gamitin ang `<ReferenceArea />` sa Recharts para kulayan ng pula ang graph kapag may nakitang anomaly ang AI.

### Step 7: Auto-Kill Logic (Safety First)
Huwag kalimutan ang pinaka-importanteng feature:
```javascript
if (aiResult.risk === 'HIGH') {
  // Papatayin ang relay sa database
  await supabase.from('devices').update({ relay_state: false }).eq('id', 'smart_plug_01');
}
```

---

## 7. Complete "Minimal Working Example" (MWE)

Heto ang tatlong (3) basic files na kailangan mo para mapagana ang system. I-copy at i-paste ang mga ito sa iyong project.

### File A: `lib/supabase.js` (Ang Connection)
```javascript
import { createClient } from '@supabase/supabase-js';

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL;
const supabaseKey = import.meta.env.VITE_SUPABASE_ANON_KEY;

export const supabase = createClient(supabaseUrl, supabaseKey);
```

### File B: `lib/gemini.js` (Ang AI Logic)
```javascript
import { GoogleGenerativeAI } from "@google/generative-ai";

const genAI = new GoogleGenerativeAI(import.meta.env.VITE_GEMINI_API_KEY);

export async function analyzePower(logs, averagePower) {
  const model = genAI.getGenerativeModel({ model: "gemini-1.5-flash" });
  
  const prompt = `Analyze these power logs. Average is ${averagePower}W. 
  If current logs > 150% of average for 10 mins, return HIGH RISK.
  Logs: ${JSON.stringify(logs)}
  Respond only in JSON: { "risk": "LOW/MEDIUM/HIGH", "reason": "..." }`;

  const result = await model.generateContent(prompt);
  return JSON.parse(result.response.text());
}
```

### File C: `App.jsx` (Ang UI at Control)
```javascript
import { useEffect, useState } from 'react';
import { supabase } from './lib/supabase';
import { analyzePower } from './lib/gemini';

function App() {
  const [logs, setLogs] = useState([]);
  const [analysis, setAnalysis] = useState(null);

  // 1. Kumuha ng data bawat 10 seconds
  useEffect(() => {
    const getData = async () => {
      const { data } = await supabase.from('power_logs').select('*').limit(10);
      setLogs(data);
      
      // 2. I-analyze gamit ang AI
      if (data.length > 0) {
        const res = await analyzePower(data, 100); // 100W as sample average
        setAnalysis(res);

        // 3. AUTO-KILL: Patayin ang relay kung HIGH RISK
        if (res.risk === 'HIGH') {
          await supabase.from('devices').update({ relay_state: false }).eq('device_id', 'smart_plug_01');
          alert("CRITICAL: Power shut off by AI due to overload!");
        }
      }
    };
    getData();
  }, []);

  return (
    <div>
      <h1>Smart Plug AI Status: {analysis?.risk || 'Scanning...'}</h1>
      <p>Reason: {analysis?.reason}</p>
      {/* Idagdag ang iyong Recharts Graph dito */}
    </div>
  );
}
```

---
*End of Implementation Guide.**
