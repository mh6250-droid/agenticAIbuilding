import React, { useState, useEffect, useMemo } from 'react';
import { 
  User, 
  ShieldCheck, 
  CreditCard, 
  Home, 
  Stethoscope, 
  Car, 
  Bell, 
  MessageSquare, 
  Zap, 
  CheckCircle2, 
  AlertCircle,
  RefreshCcw,
  ArrowRight
} from 'lucide-react';

// --- MOCK DATA ---
const INITIAL_DOCUMENTS = [
  { id: 'visa', type: 'Golden Visa', status: 'Active', expiry: '2026-10-12', authority: 'ICP', icon: ShieldCheck, color: 'text-amber-500' },
  { id: 'medical', type: 'Medical Insurance', status: 'Active', expiry: '2026-05-20', authority: 'DHA', icon: Stethoscope, color: 'text-rose-500' },
  { id: 'license', type: 'Driving License', status: 'Expiring Soon', expiry: '2026-02-15', authority: 'RTA', icon: Car, color: 'text-orange-500' },
  { id: 'lease', type: 'Ejari (Lease)', status: 'Active', expiry: '2026-08-01', authority: 'DLD', icon: Home, color: 'text-blue-500' },
];

const App = () => {
  const [documents, setDocuments] = useState(INITIAL_DOCUMENTS);
  const [logs, setLogs] = useState([
    { id: 1, text: "Agentic Layer initialized. Verifying UAE Pass credentials...", type: "system", time: "09:00 AM" },
    { id: 2, text: "Syncing with Federal Authority for Identity (ICP)... Success.", type: "system", time: "09:01 AM" }
  ]);
  const [isProcessing, setIsProcessing] = useState(false);
  const [activeTab, setActiveTab] = useState('dashboard');

  // --- AGENTIC LOGIC SIMULATION ---
  const triggerAutoRenewal = () => {
    setIsProcessing(true);
    addLog("Agent detected: Driving License expiring in 8 days. Initiating auto-renewal protocol...", "agent");
    
    setTimeout(() => {
      addLog("Verifying eye test results from trusted provider... Found (Valid).", "agent");
    }, 1500);

    setTimeout(() => {
      addLog("Liaising with RTA for payment settlement...", "agent");
    }, 3000);

    setTimeout(() => {
      setDocuments(prev => prev.map(doc => 
        doc.id === 'license' ? { ...doc, status: 'Active', expiry: '2031-02-15', color: 'text-emerald-500' } : doc
      ));
      addLog("Success: Driving License renewed. Digital copy updated in UAE Pass wallet.", "success");
      setIsProcessing(false);
    }, 5000);
  };

  const addLog = (text, type) => {
    setLogs(prev => [{
      id: Date.now(),
      text,
      type,
      time: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })
    }, ...prev]);
  };

  return (
    <div className="min-h-screen bg-slate-950 text-slate-100 font-sans p-4 md:p-8">
      {/* Header */}
      <header className="max-w-6xl mx-auto flex flex-col md:flex-row md:items-center justify-between gap-4 mb-8">
        <div>
          <h1 className="text-2xl font-bold tracking-tight flex items-center gap-2">
            <span className="bg-amber-500 p-1.5 rounded-lg text-slate-950"><Zap size={20} fill="currentColor" /></span>
            AGENTIC UAE <span className="text-amber-500/80 font-light">| Resident Avatar</span>
          </h1>
          <p className="text-slate-400 text-sm">Managing life logistics autonomously.</p>
        </div>
        <div className="flex items-center gap-3 bg-slate-900/50 p-2 rounded-full border border-slate-800">
          <div className="w-10 h-10 rounded-full bg-gradient-to-tr from-amber-500 to-yellow-200 flex items-center justify-center text-slate-900 font-bold">
            JD
          </div>
          <div className="pr-4">
            <p className="text-xs font-semibold leading-none">Jassim Al-Dhaheri</p>
            <p className="text-[10px] text-slate-500">Verified via UAE Pass</p>
          </div>
        </div>
      </header>

      <main className="max-w-6xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-8">
        
        {/* Left Column: Document Wallet */}
        <div className="lg:col-span-7 space-y-6">
          <div className="bg-slate-900/40 border border-slate-800 rounded-2xl p-6">
            <div className="flex items-center justify-between mb-6">
              <h2 className="text-lg font-semibold flex items-center gap-2">
                <CreditCard className="text-amber-500" size={20} />
                Identity & Documents
              </h2>
              <span className="text-xs text-slate-500 bg-slate-800 px-2 py-1 rounded">4 Active Records</span>
            </div>

            <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
              {documents.map((doc) => (
                <div key={doc.id} className="bg-slate-800/40 p-4 rounded-xl border border-slate-700/50 flex flex-col justify-between h-32 relative overflow-hidden group hover:border-amber-500/30 transition-colors">
                  <div className="flex justify-between items-start">
                    <doc.icon className={`${doc.color} opacity-80`} size={24} />
                    <span className={`text-[10px] uppercase font-bold px-2 py-0.5 rounded ${
                      doc.status === 'Active' ? 'bg-emerald-500/10 text-emerald-500' : 'bg-orange-500/10 text-orange-500'
                    }`}>
                      {doc.status}
                    </span>
                  </div>
                  <div>
                    <h3 className="font-medium text-sm">{doc.type}</h3>
                    <p className="text-xs text-slate-400">Expires: {doc.expiry}</p>
                  </div>
                  <div className="absolute -right-2 -bottom-2 opacity-5 group-hover:opacity-10 transition-opacity">
                    <doc.icon size={64} />
                  </div>
                </div>
              ))}
            </div>
          </div>

          {/* Quick Actions / Integration Status */}
          <div className="bg-slate-900/40 border border-slate-800 rounded-2xl p-6">
            <h2 className="text-lg font-semibold mb-4 flex items-center gap-2">
              <RefreshCcw className="text-amber-500" size={20} />
              Cross-Agency Liaison
            </h2>
            <div className="space-y-3">
              {[
                { name: 'ICP (Immigration)', status: 'Connected', latency: '12ms' },
                { name: 'DEWA (Utilities)', status: 'Connected', latency: '45ms' },
                { name: 'MOHAP (Health)', status: 'Active Link', latency: '22ms' },
                { name: 'RTA (Transport)', status: 'Connected', latency: '18ms' }
              ].map((link) => (
                <div key={link.name} className="flex items-center justify-between p-3 bg-slate-800/30 rounded-lg text-sm">
                  <span className="text-slate-300">{link.name}</span>
                  <div className="flex items-center gap-4">
                    <span className="text-[10px] text-slate-500">{link.latency}</span>
                    <span className="flex items-center gap-1.5 text-emerald-500 font-medium text-[12px]">
                      <span className="w-1.5 h-1.5 rounded-full bg-emerald-500 animate-pulse"></span>
                      {link.status}
                    </span>
                  </div>
                </div>
              ))}
            </div>
          </div>
        </div>

        {/* Right Column: Agentic Activity & Logs */}
        <div className="lg:col-span-5 space-y-6">
          <div className="bg-slate-900 border border-slate-800 rounded-2xl flex flex-col h-[600px] overflow-hidden">
            {/* Log Header */}
            <div className="p-4 border-bottom border-slate-800 bg-slate-900 flex items-center justify-between">
              <div className="flex items-center gap-2">
                <div className="w-8 h-8 rounded-lg bg-amber-500/10 flex items-center justify-center text-amber-500">
                  <MessageSquare size={18} />
                </div>
                <div>
                  <h3 className="font-semibold text-sm">Agent Activity</h3>
                  <p className="text-[10px] text-slate-500 flex items-center gap-1">
                    <span className="w-1 h-1 rounded-full bg-emerald-500"></span> Monitoring Active
                  </p>
                </div>
              </div>
              <button 
                onClick={triggerAutoRenewal}
                disabled={isProcessing}
                className={`text-xs px-3 py-1.5 rounded-lg flex items-center gap-2 transition-all ${
                  isProcessing 
                  ? 'bg-slate-800 text-slate-500 cursor-not-allowed' 
                  : 'bg-amber-500 text-slate-950 font-bold hover:bg-amber-400'
                }`}
              >
                {isProcessing ? <RefreshCcw size={14} className="animate-spin" /> : <Zap size={14} />}
                Test Trigger
              </button>
            </div>

            {/* Log Body */}
            <div className="flex-grow overflow-y-auto p-4 space-y-4 scrollbar-hide">
              {logs.map((log) => (
                <div key={log.id} className={`flex flex-col gap-1 max-w-[90%] ${log.type === 'agent' || log.type === 'success' ? 'mr-auto' : 'ml-auto items-end'}`}>
                  <div className={`p-3 rounded-2xl text-sm ${
                    log.type === 'agent' ? 'bg-amber-500/10 text-amber-200 border border-amber-500/20' :
                    log.type === 'success' ? 'bg-emerald-500/10 text-emerald-200 border border-emerald-500/20' :
                    'bg-slate-800 text-slate-300 border border-slate-700'
                  }`}>
                    {log.text}
                  </div>
                  <span className="text-[10px] text-slate-600 px-2">{log.time}</span>
                </div>
              ))}
              
              {isProcessing && (
                <div className="flex gap-2 p-3 bg-amber-500/5 border border-dashed border-amber-500/30 rounded-xl animate-pulse">
                  <div className="flex gap-1 mt-1">
                    <div className="w-1 h-1 bg-amber-500 rounded-full animate-bounce"></div>
                    <div className="w-1 h-1 bg-amber-500 rounded-full animate-bounce [animation-delay:0.2s]"></div>
                    <div className="w-1 h-1 bg-amber-500 rounded-full animate-bounce [animation-delay:0.4s]"></div>
                  </div>
                  <span className="text-xs text-amber-500/70 italic">Agent processing liaison...</span>
                </div>
              )}
            </div>

            {/* Log Footer / Input simulation */}
            <div className="p-4 bg-slate-950/50 border-t border-slate-800">
              <div className="relative">
                <input 
                  type="text" 
                  placeholder="Ask your avatar to check something..." 
                  className="w-full bg-slate-900 border border-slate-700 rounded-xl py-3 px-4 text-sm focus:outline-none focus:border-amber-500 transition-colors pr-10"
                />
                <button className="absolute right-3 top-2.5 text-slate-500 hover:text-amber-500">
                  <ArrowRight size={20} />
                </button>
              </div>
            </div>
          </div>
        </div>
      </main>

      {/* Footer Branding */}
      <footer className="max-w-6xl mx-auto mt-12 pt-8 border-t border-slate-900 flex flex-col md:flex-row justify-between items-center text-slate-500 text-sm gap-4">
        <p>&copy; 2026 Agentic UAE Initiative. Developed for the Prime Minister's Office.</p>
        <div className="flex gap-6">
          <a href="#" className="hover:text-amber-500">Security Audit</a>
          <a href="#" className="hover:text-amber-500">Privacy Policy</a>
          <a href="#" className="hover:text-amber-500">Documentation</a>
        </div>
      </footer>
    </div>
  );
};

export default App;# agenticAIbuilding
