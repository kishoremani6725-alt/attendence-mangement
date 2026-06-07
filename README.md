import React, { useState, useEffect } from 'react';
import { motion, AnimatePresence } from 'framer-motion';
import { Brain, Activity, ShieldCheck, Users, Code, Database, Cpu, ChevronRight } from 'lucide-react';

export default function App() {
  const [activeTab, setActiveTab] = useState('dashboard');

  return (
    <div className="min-h-screen bg-[#0f172a] text-slate-100 selection:bg-cyan-500/30 selection:text-cyan-200 font-sans">
      {/* Navbar */}
      <nav className="fixed w-full z-50 bg-[#0f172a]/80 backdrop-blur-md border-b border-slate-800 p-6">
        <div className="max-w-7xl mx-auto flex justify-between items-center">
          <div className="flex items-center gap-2 font-bold text-xl text-cyan-400">
            <Brain className="w-8 h-8" />
            <span>NEURO<span className="text-white">PREDICT</span></span>
          </div>
          <div className="hidden md:flex gap-8 text-sm font-medium text-slate-400">
            <a href="#hero" className="hover:text-cyan-400 transition-colors">Home</a>
            <a href="#dashboard" className="hover:text-cyan-400 transition-colors">Dashboard</a>
            <a href="#credits" className="hover:text-cyan-400 transition-colors">Team</a>
          </div>
        </div>
      </nav>

      {/* Hero Section */}
      <section id="hero" className="pt-32 pb-20 px-6">
        <div className="max-w-7xl mx-auto grid lg:grid-cols-2 gap-12 items-center">
          <motion.div 
            initial={{ opacity: 0, x: -50 }}
            animate={{ opacity: 1, x: 0 }}
            transition={{ duration: 0.8 }}
          >
            <h1 className="text-6xl font-bold mb-6 leading-tight">
              Predicting Seizures, <br/>
              <span className="text-cyan-400">Restoring Control</span>
            </h1>
            <p className="text-lg text-slate-400 mb-8 max-w-lg">
              Leveraging advanced CNN-LSTM architectures and Attention mechanisms to transform raw EEG signals into early, life-saving warnings for epilepsy management.
            </p>
            <div className="flex gap-4">
              <button className="bg-cyan-500 hover:bg-cyan-400 text-slate-900 px-8 py-3 rounded-full font-semibold transition-all">Explore Research</button>
              <button className="border border-slate-700 hover:bg-slate-800 px-8 py-3 rounded-full font-semibold transition-all">View Methodology</button>
            </div>
          </motion.div>

          {/* Abstract Waveform Animation */}
          <motion.div 
            className="relative h-80 rounded-2xl bg-gradient-to-br from-slate-900 to-slate-800 border border-slate-700/50 p-8 overflow-hidden"
            initial={{ opacity: 0, scale: 0.9 }}
            animate={{ opacity: 1, scale: 1 }}
            transition={{ duration: 1 }}
          >
            <div className="absolute inset-0 opacity-20">
              {[...Array(5)].map((_, i) => (
                <motion.div 
                  key={i}
                  className="h-px w-full bg-cyan-400 my-16"
                  animate={{ x: [-100, 100] }}
                  transition={{ repeat: Infinity, duration: 2 + i, ease: "linear" }}
                />
              ))}
            </div>
            <div className="relative z-10 flex flex-col justify-center h-full">
              <h3 className="text-cyan-400 text-sm uppercase tracking-widest font-bold mb-4">Signal Processing</h3>
              <p className="text-2xl font-light">Analyzing preictal electrical fingerprints to ensure timely detection.</p>
            </div>
          </motion.div>
        </div>
      </section>

      {/* Dashboard Preview Section */}
      <section id="dashboard" className="py-20 bg-[#060b18] px-6">
        <div className="max-w-7xl mx-auto">
          <h2 className="text-4xl font-bold mb-12 text-center">Interactive Monitoring</h2>
          <div className="grid md:grid-cols-3 gap-6">
            <DashboardCard title="Normal" value="Stable" color="text-green-400" />
            <DashboardCard title="Preictal" value="Alert" color="text-amber-400" />
            <DashboardCard title="Ictal" value="Critical" color="text-red-400" />
          </div>
        </div>
      </section>

      {/* Project Details */}
      <section id="credits" className="py-20 px-6">
        <div className="max-w-7xl mx-auto">
          <div className="bg-slate-900/50 backdrop-blur-md border border-slate-700 rounded-3xl p-12">
            <h2 className="text-3xl font-bold mb-12 flex items-center gap-3">
              <Users className="text-cyan-400" /> Project Details
            </h2>
            <div className="grid md:grid-cols-2 gap-12">
              <div>
                <h4 className="text-slate-400 uppercase text-sm mb-2">Faculty Guide</h4>
                <p className="text-2xl font-semibold mb-6">S. Gowri <span className="text-base text-slate-500 font-normal">, Dept of BME</span></p>
                <h4 className="text-slate-400 uppercase text-sm mb-2">Batch 12 Members</h4>
                <ul className="space-y-2 text-xl font-light">
                  <li>Kishore M (23BEBME032)</li>
                  <li>Radhika L K (23BEBME048)</li>
                  <li>Tharshana Maari P (23BEBME056)</li>
                </ul>
              </div>
              <div className="flex flex-col gap-4">
                <TechIcon icon={<Code />} name="React & Tailwind" />
                <TechIcon icon={<Database />} name="MongoDB Storage" />
                <TechIcon icon={<Cpu />} name="FastAPI & Keras" />
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="py-10 text-center text-slate-600 text-sm">
        <p>© 2026 Karpagam Academy of Higher Education. Biomedical Engineering Project Phase-1.</p>
      </footer>
    </div>
  );
}


function DashboardCard({ title, value, color }) {
  return (
    <motion.div 
      whileHover={{ y: -10 }}
      className="bg-slate-800/40 p-8 rounded-2xl border border-slate-700 hover:border-cyan-500/50 transition-colors"
    >
      <Activity className="w-8 h-8 text-cyan-400 mb-4" />
      <h3 className="text-slate-400 text-sm mb-1">{title} State</h3>
      <p className={`text-3xl font-bold ${color}`}>{value}</p>
    </motion.div>
  );
}

function TechIcon({ icon, name }) {
  return (
    <div className="flex items-center gap-4 bg-slate-800 p-4 rounded-xl border border-slate-700">
      <div className="text-cyan-400">{icon}</div>
      <span className="font-semibold">{name}</span>
    </div>
  );
}
