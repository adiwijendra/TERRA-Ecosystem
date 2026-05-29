import React, { useState } from 'react';
import { 
  ScanLine, Map, TrendingUp, ShieldCheck, FileText, 
  Leaf, ChevronRight, Activity, Droplets, Sun, 
  Wind, AlertCircle, CheckCircle2, Lock, Wallet, 
  BarChart3, QrCode, Cpu, ArrowRightLeft, Users, 
  Bot, Award, Medal, MessageSquare, Sprout, Zap, 
  AlertTriangle, Target, Globe, BookOpen, CloudRain,
  Building2, Truck, Eye, Smartphone, Download
} from 'lucide-react';


const PRODUCT_DATA = {
  id: "TR-2026-8891A",
  name: "Beras Merah Organik Premium",
  variety: "Padi Merah Bali (Lokal)",
  farmer: "I Komang Adi Wijendra",
  location: "Subak Jatiluwih, Tabanan, Bali",
  harvestDate: "24 Mei 2026",
  certifications: ["SNI Organik", "Fair Trade", "Low Carbon"],
  rating: 4.9,
  carbonOffset: "-1.2 Ton CO2e",
  waterEfficiency: "94% (Sistem Subak IoT)",
  fertilizer: "100% Pupuk Organik Cair (Kotoran Sapi & Kompos Daun)",
  cultivationMethod: "SRI (System of Rice Intensification) Organik"
};

const TRACE_TIMELINE = [
  { stage: "Petani (Hulu)", date: "24 Mei 2026", price: "Rp 15.000/kg", status: "Panen & Verifikasi", txHash: "0x8f4c...b2a1", actor: "Subak Jatiluwih", icon: <Leaf className="w-5 h-5" /> },
  { stage: "Koperasi/Pengepul", date: "26 Mei 2026", price: "Rp 17.500/kg", status: "Quality Control & Kemas", txHash: "0x9a1d...c4b2", actor: "Koperasi Tani Harapan", icon: <ShieldCheck className="w-5 h-5" /> },
  { stage: "Distributor Logistik", date: "28 Mei 2026", price: "Rp 21.000/kg", status: "Transit Pengiriman", txHash: "0x3e2b...d5f3", actor: "Bali Agro Logistics", icon: <ArrowRightLeft className="w-5 h-5" /> },
  { stage: "Ritel (Hilir)", date: "30 Mei 2026", price: "Rp 28.000/kg", status: "Tersedia di Rak", txHash: "0x7c4f...e6a4", actor: "FreshMarket Denpasar", icon: <ScanLine className="w-5 h-5" /> },
];

const MARKET_PRICES = [
  { commodity: "Beras Merah", price: "Rp 28.000", trend: "+2.5%", farmerMargin: "53%" },
  { commodity: "Beras Putih Premium", price: "Rp 16.500", trend: "+1.2%", farmerMargin: "48%" },
  { commodity: "Jagung Manis", price: "Rp 8.000", trend: "-0.5%", farmerMargin: "60%" },
  { commodity: "Cabai Rawit Merah", price: "Rp 45.000", trend: "+12.4%", farmerMargin: "75%" },
];

const CONTRACTS = [
  { id: "SC-9921", buyer: "FreshMarket Denpasar", volume: "2 Ton", value: "Rp 35.000.000", status: "Menunggu Pengiriman", lockDate: "01 Jun 2026" },
  { id: "SC-9918", buyer: "PT Bali Agro", volume: "5 Ton", value: "Rp 87.500.000", status: "Selesai (Otomatis Dibayar)", lockDate: "15 Mei 2026" },
];

export default function TerraApp() {
  const [role, setRole] = useState('petani'); // Roles: petani, distributor, pemerintah, konsumen_web
  const [activeTab, setActiveTab] = useState('dashboard');
  const [isScanning, setIsScanning] = useState(false);

  // Sync activeTab when role changes to avoid out-of-bounds tabs
  const handleRoleChange = (newRole) => {
    setRole(newRole);
    if (newRole === 'distributor') setActiveTab('shipments');
    else if (newRole === 'pemerintah') setActiveTab('macro-analytics');
    else if (newRole === 'konsumen_web') setActiveTab('public-view');
    else setActiveTab('dashboard');
  };

  return (
    <div className="flex h-screen bg-slate-950 text-slate-200 font-sans overflow-hidden">
      
      {/* SIDEBAR NAVIGATION */}
      <nav className="w-64 bg-slate-900 border-r border-slate-800 flex flex-col hidden lg:flex">
        <div className="p-6 flex items-center gap-3">
          <div className="w-10 h-10 rounded-xl bg-emerald-500/20 flex items-center justify-center border border-emerald-500/30 shadow-[0_0_15px_rgba(16,185,129,0.2)]">
            <Cpu className="text-emerald-400 w-6 h-6" />
          </div>
          <div>
            <h1 className="text-2xl font-bold bg-gradient-to-r from-emerald-400 to-teal-300 bg-clip-text text-transparent tracking-wider">
              TERRA
            </h1>
            <p className="text-[10px] text-slate-500 uppercase tracking-widest mt-0.5">Ecosystem</p>
          </div>
        </div>

        {/* ROLE SIMULATOR PICKER */}
        <div className="px-4 mb-4">
          <div className="p-3 bg-slate-950 rounded-xl border border-slate-800">
            <p className="text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-2">Simulasikan Peran:</p>
            <div className="grid grid-cols-2 gap-1 text-xs">
              <button onClick={() => handleRoleChange('petani')} className={`py-1.5 px-2 rounded-lg font-medium transition-colors ${role === 'petani' ? 'bg-emerald-500 text-slate-950 font-bold' : 'bg-slate-900 text-slate-400 hover:text-slate-200'}`}>Petani</button>
              <button onClick={() => handleRoleChange('distributor')} className={`py-1.5 px-2 rounded-lg font-medium transition-colors ${role === 'distributor' ? 'bg-teal-500 text-slate-950 font-bold' : 'bg-slate-900 text-slate-400 hover:text-slate-200'}`}>Logistik</button>
              <button onClick={() => handleRoleChange('pemerintah')} className={`py-1.5 px-2 rounded-lg font-medium transition-colors ${role === 'pemerintah' ? 'bg-indigo-500 text-white font-bold' : 'bg-slate-900 text-slate-400 hover:text-slate-200'}`}>Pemerintah</button>
              <button onClick={() => handleRoleChange('konsumen_web')} className={`py-1.5 px-2 rounded-lg font-medium transition-colors ${role === 'konsumen_web' ? 'bg-amber-500 text-slate-950 font-bold' : 'bg-slate-900 text-slate-400 hover:text-slate-200'}`}>Web QR</button>
            </div>
          </div>
        </div>

        <div className="flex-1 px-4 py-2 space-y-1 overflow-y-auto custom-scrollbar">
          
          {/* PETANI TABS */}
          {role === 'petani' && (
            <>
              <p className="px-4 text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-2">Main Menu (Petani)</p>
              <NavItem active={activeTab === 'dashboard'} onClick={() => setActiveTab('dashboard')} icon={<BarChart3 />} label="Profil & Reputasi" />
              <NavItem active={activeTab === 'ai-advisor'} onClick={() => setActiveTab('ai-advisor')} icon={<Bot />} label="Terra AI Advisor" />
              <NavItem active={activeTab === 'traceability'} onClick={() => setActiveTab('traceability')} icon={<ScanLine />} label="Traceability" />
              <NavItem active={activeTab === 'market'} onClick={() => setActiveTab('market')} icon={<TrendingUp />} label="Pasar & Harga" />
              <NavItem active={activeTab === 'contract'} onClick={() => setActiveTab('contract')} icon={<FileText />} label="Smart Contract" />
              <NavItem active={activeTab === 'insurance'} onClick={() => setActiveTab('insurance')} icon={<ShieldCheck />} label="Asuransi & Mitigasi" />
              
              <p className="px-4 text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-2 mt-6">Networking</p>
              <NavItem active={activeTab === 'community'} onClick={() => setActiveTab('community')} icon={<Users />} label="Terra Community" />
            </>
          )}

          {/* DISTRIBUTOR TABS */}
          {role === 'distributor' && (
            <>
              <p className="px-4 text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-2">Main Menu (Distributor)</p>
              <NavItem active={activeTab === 'shipments'} onClick={() => setActiveTab('shipments')} icon={<Truck />} label="Armada & Pengiriman" />
              <NavItem active={activeTab === 'contract'} onClick={() => setActiveTab('contract')} icon={<FileText />} label="Smart Contract Escrow" />
              <NavItem active={activeTab === 'traceability'} onClick={() => setActiveTab('traceability')} icon={<ScanLine />} label="Log Rantai Pasok" />
            </>
          )}

          {/* PEMERINTAH TABS */}
          {role === 'pemerintah' && (
            <>
              <p className="px-4 text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-2">Main Menu (Regulator)</p>
              <NavItem active={activeTab === 'macro-analytics'} onClick={() => setActiveTab('macro-analytics')} icon={<Building2 />} label="Sains Pangan Makro" />
              <NavItem active={activeTab === 'subsidies'} onClick={() => setActiveTab('subsidies')} icon={<Award />} label="Verifikasi & Subsidi" />
              <NavItem active={activeTab === 'market'} onClick={() => setActiveTab('market')} icon={<TrendingUp />} label="Monit Harga Nasional" />
            </>
          )}

          {/* KONSUMEN WEB PREVIEW TABS */}
          {role === 'konsumen_web' && (
            <>
              <p className="px-4 text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-2">Konsumen Web Preview</p>
              <NavItem active={activeTab === 'public-view'} onClick={() => setActiveTab('public-view')} icon={<Eye />} label="Landing Page Lacak QR" />
            </>
          )}

        </div>

        {/* Dynamic Sidebar User Status */}
        <div className="p-6 border-t border-slate-800 bg-slate-900/50">
          <div className="flex items-center gap-3">
            <div className={`w-10 h-10 rounded-full p-0.5 shadow-lg
              ${role === 'petani' ? 'from-emerald-400 to-teal-600 bg-gradient-to-br shadow-emerald-500/15' : 
                role === 'distributor' ? 'from-teal-400 to-cyan-600 bg-gradient-to-br shadow-teal-500/15' : 
                role === 'pemerintah' ? 'from-indigo-400 to-blue-600 bg-gradient-to-br shadow-indigo-500/15' : 'from-amber-400 to-orange-500 bg-gradient-to-br'}`}>
               <div className="w-full h-full bg-slate-900 rounded-full flex items-center justify-center">
                 <span className="text-sm font-bold text-white uppercase">{role.charAt(0)}</span>
               </div>
            </div>
            <div>
              <p className="text-sm font-bold text-slate-200">
                {role === 'petani' ? 'Adi Wijendra' : 
                 role === 'distributor' ? 'Logistics Partner' : 
                 role === 'pemerintah' ? 'Dinas Pertanian RI' : 'Tamu (Scan Web QR)'}
              </p>
              <div className="flex items-center gap-1 mt-0.5">
                <Medal className="w-3 h-3 text-amber-400" />
                <p className="text-[10px] text-amber-400 font-medium tracking-wide">
                  {role === 'petani' ? 'Elite Agronomist (Tier 1)' : 
                   role === 'distributor' ? 'Verified Logistics Nodes' : 
                   role === 'pemerintah' ? 'National Authority' : 'Public Auditor'}
                </p>
              </div>
            </div>
          </div>
        </div>
      </nav>

      {/* MOBILE NAV (Bottom) - Support dynamic modes */}
      <div className="lg:hidden fixed bottom-0 left-0 right-0 bg-slate-900 border-t border-slate-800 z-50 flex justify-around p-2 pb-safe overflow-x-auto">
          {role === 'petani' && (
            <>
              <MobileNavItem active={activeTab === 'dashboard'} onClick={() => setActiveTab('dashboard')} icon={<BarChart3 />} label="Profil" />
              <MobileNavItem active={activeTab === 'ai-advisor'} onClick={() => setActiveTab('ai-advisor')} icon={<Bot />} label="AI" />
              <MobileNavItem active={activeTab === 'traceability'} onClick={() => setActiveTab('traceability')} icon={<ScanLine />} label="Lacak" />
              <MobileNavItem active={activeTab === 'market'} onClick={() => setActiveTab('market')} icon={<TrendingUp />} label="Pasar" />
              <MobileNavItem active={activeTab === 'community'} onClick={() => setActiveTab('community')} icon={<Users />} label="Forum" />
            </>
          )}
          {role === 'distributor' && (
            <>
              <MobileNavItem active={activeTab === 'shipments'} onClick={() => setActiveTab('shipments')} icon={<Truck />} label="Kirim" />
              <MobileNavItem active={activeTab === 'contract'} onClick={() => setActiveTab('contract')} icon={<FileText />} label="Kontrak" />
              <MobileNavItem active={activeTab === 'traceability'} onClick={() => setActiveTab('traceability')} icon={<ScanLine />} label="Lacak" />
            </>
          )}
          {role === 'pemerintah' && (
            <>
              <MobileNavItem active={activeTab === 'macro-analytics'} onClick={() => setActiveTab('macro-analytics')} icon={<Building2 />} label="Sains" />
              <MobileNavItem active={activeTab === 'subsidies'} onClick={() => setActiveTab('subsidies')} icon={<Award />} label="Subsidi" />
              <MobileNavItem active={activeTab === 'market'} onClick={() => setActiveTab('market')} icon={<TrendingUp />} label="Pasar" />
            </>
          )}
          {role === 'konsumen_web' && (
            <MobileNavItem active={activeTab === 'public-view'} onClick={() => setActiveTab('public-view')} icon={<Eye />} label="Landing Lacak" />
          )}
          {/* Quick role switcher for mobile accessibility */}
          <button 
            onClick={() => {
              const roles = ['petani', 'distributor', 'pemerintah', 'konsumen_web'];
              const nextIndex = (roles.indexOf(role) + 1) % roles.length;
              handleRoleChange(roles[nextIndex]);
            }}
            className="flex flex-col items-center justify-center p-2 text-slate-400 bg-slate-950/40 rounded-xl"
          >
            <Smartphone className="w-5 h-5 text-emerald-400" />
            <span className="text-[10px] text-slate-500 font-bold uppercase">{role}</span>
          </button>
      </div>

      {/* MAIN CONTENT AREA */}
      <main className="flex-1 overflow-y-auto overflow-x-hidden relative scroll-smooth pb-24 lg:pb-0">
        
        {/* Glow Effects matching roles */}
        <div className={`absolute top-0 left-1/2 -translate-x-1/2 w-[800px] h-[300px] blur-[120px] rounded-full pointer-events-none transition-all duration-500
          ${role === 'petani' ? 'bg-emerald-500/5' : 
            role === 'distributor' ? 'bg-teal-500/5' : 
            role === 'pemerintah' ? 'bg-indigo-500/5' : 'bg-amber-500/5'}`}></div>

        <div className="p-4 md:p-8 max-w-7xl mx-auto relative z-10">
          
          {/* Header Dynamic Title */}
          <header className="flex flex-col md:flex-row justify-between items-start md:items-center mb-8 gap-4">
            <div>
              <div className="flex items-center gap-2 mb-1">
                <span className={`text-[10px] font-bold px-2 py-0.5 rounded uppercase border 
                  ${role === 'petani' ? 'text-emerald-400 bg-emerald-500/10 border-emerald-500/25' : 
                    role === 'distributor' ? 'text-teal-400 bg-teal-500/10 border-teal-500/25' : 
                    role === 'pemerintah' ? 'text-indigo-400 bg-indigo-500/10 border-indigo-500/25' : 'text-amber-400 bg-amber-500/10 border-amber-500/25'}`}>
                  Peran Saat Ini: {role}
                </span>
                {role !== 'konsumen_web' && (
                  <span className="text-slate-500 text-[10px]">• Simulasi Penuh</span>
                )}
              </div>
              <h2 className="text-3xl font-bold text-white capitalize tracking-tight flex items-center gap-3">
                {activeTab === 'dashboard' && 'Reputasi & Rapor Digital'}
                {activeTab === 'ai-advisor' && 'Terra AI Advisor'}
                {activeTab === 'traceability' && 'Pelacakan Rantai Pasok'}
                {activeTab === 'market' && 'Transparansi Pasar & Margin'}
                {activeTab === 'contract' && 'Kontrak Cerdas (Escrow)'}
                {activeTab === 'insurance' && 'Mitigasi & Asuransi'}
                {activeTab === 'community' && 'Terra Connect Community'}
                {activeTab === 'shipments' && 'Pelacakan Logistik Armada'}
                {activeTab === 'macro-analytics' && 'Sains & Ketahanan Pangan Makro'}
                {activeTab === 'subsidies' && 'Sistem Subsidi Berbasis Skor'}
                {activeTab === 'public-view' && 'Sertifikat Ketertelusuran Terverifikasi'}
              </h2>
              <p className="text-slate-400 mt-1 text-sm">
                {role === 'pemerintah' ? 'Portal pemantauan kedaulatan pangan, emisi karbon nasional, dan audit asimetri pasar.' : 
                 role === 'distributor' ? 'Pencatatan rantai distribusi logistik, integrasi sensor suhu, dan smart escrow.' :
                 role === 'konsumen_web' ? 'Halaman web responsif tanpa perlu instalasi aplikasi - Transparansi mutlak dari sawah.' :
                 'Portofolio pertanian modern berbasis blockchain & data empiris.'}
              </p>
            </div>
            
            {activeTab === 'traceability' && (
              <button 
                onClick={() => setIsScanning(!isScanning)}
                className="bg-emerald-500 hover:bg-emerald-600 text-slate-950 font-semibold px-5 py-2.5 rounded-xl flex items-center gap-2 transition-all shadow-[0_0_20px_rgba(16,185,129,0.3)]">
                <QrCode className="w-5 h-5" />
                {isScanning ? 'Tutup Pemindai' : 'Simulasi Scan QR'}
              </button>
            )}
          </header>

          {/* VIEWS ROUTING */}
          {activeTab === 'dashboard' && <DashboardView />}
          {activeTab === 'ai-advisor' && <AIAdvisorView />}
          {activeTab === 'community' && <CommunityView />}
          {activeTab === 'traceability' && <TraceabilityView isScanning={isScanning} />}
          {activeTab === 'market' && <MarketView />}
          {activeTab === 'contract' && <ContractView />}
          {activeTab === 'insurance' && <InsuranceView />}
          
          {/* DISTRIBUTOR EXCLUSIVE VIEWS */}
          {activeTab === 'shipments' && <DistributorShipmentsView />}

          {/* GOVERNEMENT EXCLUSIVE VIEWS */}
          {activeTab === 'macro-analytics' && <GovernmentMacroView />}
          {activeTab === 'subsidies' && <GovernmentSubsidiesView />}

          {/* KONSUMEN QR SCAN PUBLIC LANDING VIEW */}
          {activeTab === 'public-view' && <KonsumenPublicView />}

        </div>
      </main>
    </div>
  );
}


function DashboardView() {
  return (
    <div className="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
      
      {/* HEADER: BADGES & PRESTIGE */}
      <div className="bg-gradient-to-r from-slate-900 to-slate-900/50 border border-slate-800 rounded-2xl p-6 flex flex-col md:flex-row items-center gap-6 relative overflow-hidden">
        <div className="absolute right-0 top-0 w-64 h-64 bg-amber-500/5 rounded-full blur-3xl pointer-events-none"></div>
        
        <div className="w-24 h-24 rounded-2xl bg-gradient-to-br from-amber-400 to-orange-600 p-1 shrink-0 shadow-[0_0_30px_rgba(251,191,36,0.2)]">
          <div className="w-full h-full bg-slate-900 rounded-xl flex items-center justify-center relative overflow-hidden">
            <Award className="w-12 h-12 text-amber-400 relative z-10" />
            <div className="absolute inset-0 bg-amber-400/10 animate-pulse"></div>
          </div>
        </div>
        
        <div className="flex-1 text-center md:text-left z-10">
          <div className="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/10 border border-amber-500/20 text-amber-400 text-xs font-bold uppercase tracking-wider mb-2">
            <Target className="w-3 h-3" /> Peringkat Tier 1
          </div>
          <h3 className="text-2xl font-bold text-white mb-1">Master Agronomist <span className="text-slate-500 font-normal">| Lv. 42</span></h3>
          <p className="text-slate-400 text-sm">Diakui oleh jaringan TERRA sebagai pelopor pertanian presisi dan berkelanjutan. Reputasi Anda memberikan akses prioritas ke investor sosial dan kontrak premium.</p>
        </div>

        <div className="flex gap-3 z-10 shrink-0">
          <div className="flex flex-col items-center justify-center p-3 bg-slate-950 border border-slate-800 rounded-xl">
            <ShieldCheck className="w-6 h-6 text-emerald-400 mb-1" />
            <span className="text-xs font-bold text-slate-300">Verified</span>
          </div>
          <div className="flex flex-col items-center justify-center p-3 bg-slate-950 border border-slate-800 rounded-xl">
            <Leaf className="w-6 h-6 text-teal-400 mb-1" />
            <span className="text-xs font-bold text-slate-300">100% Org</span>
          </div>
        </div>
      </div>

      {/* MAIN TERRA SCORE & RAPOR DIGITAL */}
      <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
        
        {/* Left: Overall Score */}
        <div className="bg-slate-900 border border-emerald-500/30 rounded-2xl p-8 relative overflow-hidden flex flex-col justify-center items-center text-center shadow-[0_0_40px_rgba(16,185,129,0.05)]">
          <div className="absolute inset-0 bg-gradient-to-b from-emerald-500/5 to-transparent pointer-events-none"></div>
          <h3 className="text-slate-400 text-sm font-bold uppercase tracking-widest mb-6">TerraScore (Kredit & Reputasi)</h3>
          
          <div className="relative w-48 h-48 flex items-center justify-center mb-6">
            <svg className="w-full h-full transform -rotate-90 absolute inset-0">
              <circle cx="96" cy="96" r="88" stroke="currentColor" strokeWidth="8" fill="transparent" className="text-slate-800" />
              <circle cx="96" cy="96" r="88" stroke="currentColor" strokeWidth="8" fill="transparent" strokeDasharray="550" strokeDashoffset="120" className="text-emerald-400 drop-shadow-[0_0_10px_rgba(52,211,153,0.8)] transition-all duration-1000" strokeLinecap="round" />
            </svg>
            <div className="flex flex-col items-center">
              <span className="text-6xl font-black text-white tracking-tighter">785</span>
              <span className="text-sm font-medium text-emerald-400 mt-1">Excellent / A+</span>
            </div>
          </div>
          
          <p className="text-slate-400 text-xs max-w-[200px] leading-relaxed">
            Skor dihitung dari metrik on-chain, analitik IoT, dan umpan balik pembeli terverifikasi.
          </p>
        </div>

        {/* Right: Detailed Report Card */}
        <div className="lg:col-span-2 bg-slate-900 border border-slate-800 rounded-2xl p-6 lg:p-8">
          <h3 className="text-lg font-bold text-white mb-6 flex items-center gap-2">
            <Activity className="w-5 h-5 text-emerald-400" /> Rapor Performa Pertanian
          </h3>
          
          <div className="grid grid-cols-1 md:grid-cols-2 gap-x-8 gap-y-6">
            {/* Stat Item */}
            <StatBar label="Konsistensi Volume Panen" value="95%" color="bg-emerald-500" desc="3 Musim terakhir stabil" />
            <StatBar label="Histori Kualitas (Grade A)" value="92%" color="bg-teal-500" desc="Berdasarkan QC Pengepul" />
            <StatBar label="Tingkat Keberhasilan Panen" value="98%" color="bg-blue-500" desc="Risiko gagal panen sangat rendah (<2%)" />
            <StatBar label="Sertifikasi Organik" value="100%" color="bg-green-500" desc="SNI & Standar Global (Valid)" />
            <StatBar label="Penyelesaian Smart Contract" value="100%" color="bg-amber-400" desc="Tidak ada wanprestasi" />
            <StatBar label="Loyalitas Buyer" value="88%" color="bg-indigo-500" desc="Tingkat pembelian ulang (Retention)" />
          </div>
        </div>
      </div>

      {/* SUSTAINABLE FARMING & METHODS */}
      <div className="bg-slate-900 border border-slate-800 rounded-2xl p-6 lg:p-8">
        <div className="flex flex-col md:flex-row justify-between items-start md:items-center mb-6 gap-4">
          <div>
            <h3 className="text-lg font-bold text-white flex items-center gap-2">
              <Globe className="w-5 h-5 text-teal-400" /> Profil Praktik Berkelanjutan (Sustainable Farming)
            </h3>
            <p className="text-slate-400 text-sm mt-1">Transparansi hulu untuk konsumen sadar lingkungan & ESG Investor.</p>
          </div>
          <span className="bg-teal-500/10 text-teal-400 border border-teal-500/20 px-4 py-2 rounded-xl text-sm font-bold flex items-center gap-2">
            Eco-Score: 94/100
          </span>
        </div>

        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          <InfoCard icon={<Zap className="w-5 h-5 text-amber-400" />} title="Jejak Karbon (Emisi)" value={PRODUCT_DATA.carbonOffset} sub="Carbon Negative (Regeneratif)" />
          <InfoCard icon={<Droplets className="w-5 h-5 text-blue-400" />} title="Efisiensi Air" value={PRODUCT_DATA.waterEfficiency} sub="Irigasi Subak Presisi IoT" />
          <InfoCard icon={<Sprout className="w-5 h-5 text-green-400" />} title="Pupuk & Nutrisi" value="100% Alami" sub="Kompos Mandiri & POC" />
          <InfoCard icon={<Leaf className="w-5 h-5 text-emerald-400" />} title="Metode Budidaya" value={PRODUCT_DATA.cultivationMethod} sub="Rotasi Tanaman & Bebas Pestisida" />
        </div>
      </div>
    </div>
  );
}


function AIAdvisorView() {
  return (
    <div className="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
      
      {/* Intro AI Banner */}
      <div className="bg-gradient-to-r from-indigo-900/40 to-slate-900 border border-indigo-500/30 rounded-2xl p-6 flex items-start gap-4">
        <div className="w-12 h-12 rounded-full bg-indigo-500/20 flex items-center justify-center shrink-0 border border-indigo-500/50">
          <Bot className="w-6 h-6 text-indigo-400" />
        </div>
        <div>
          <h3 className="text-xl font-bold text-white mb-1">Terra AI Processing Engine <span className="text-xs bg-indigo-500/20 text-indigo-300 px-2 py-0.5 rounded ml-2 align-middle">Online</span></h3>
          <p className="text-slate-400 text-sm leading-relaxed max-w-3xl">
            Sistem menganalisis data satelit cuaca, tren pasar global, sensor IoT lahan Anda, dan data historis blockchain untuk memberikan rekomendasi agribisnis dengan akurasi 94%.
          </p>
        </div>
      </div>

      <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
        
        {/* Anomaly Detection (Crucial Feature) */}
        <div className="bg-slate-900 border border-red-500/30 rounded-2xl p-6 relative overflow-hidden group">
          <div className="absolute top-0 right-0 p-4 opacity-10 group-hover:opacity-20 transition-opacity">
            <AlertTriangle className="w-24 h-24 text-red-500" />
          </div>
          <div className="flex items-center gap-2 mb-4">
            <div className="w-2 h-2 rounded-full bg-red-500 animate-pulse"></div>
            <h4 className="font-bold text-red-400">Deteksi Anomali Harga Tengkulak</h4>
          </div>
          <p className="text-slate-300 mb-4 text-sm">
            AI mendeteksi penawaran dari <span className="font-mono text-red-300 bg-red-500/10 px-1 rounded">Broker Lokal X</span> berada <strong>18% di bawah</strong> harga wajar pasar terdesentralisasi minggu ini.
          </p>
          <div className="bg-slate-950 p-4 rounded-xl border border-slate-800">
            <p className="text-xs text-slate-500 mb-1">Rekomendasi Tindakan:</p>
            <p className="text-sm text-emerald-400 font-medium">Tolak penawaran. Alihkan 2 Ton sisa panen ke 'FreshMarket Bali' via Smart Contract (Potensi +Rp 4.5Jt).</p>
            <button className="mt-3 w-full bg-slate-800 hover:bg-slate-700 text-white text-xs font-bold py-2 rounded-lg transition-colors border border-slate-700">
              Buat Smart Contract Alternatif
            </button>
          </div>
        </div>

        {/* Planting Recommendation */}
        <div className="bg-slate-900 border border-slate-800 rounded-2xl p-6 hover:border-emerald-500/30 transition-colors">
          <h4 className="font-bold text-white mb-4 flex items-center gap-2">
            <Sprout className="w-5 h-5 text-emerald-400" /> Rekomendasi Penanaman (Q3 2026)
          </h4>
          <div className="space-y-4">
            <div className="flex justify-between items-center pb-3 border-b border-slate-800">
              <div>
                <p className="text-sm font-medium text-slate-200">Beras Merah Varietas Tahan Kering</p>
                <p className="text-xs text-slate-500">Prediksi El Nino moderat di bulan Agustus</p>
              </div>
              <span className="text-emerald-400 font-bold text-sm">Match 98%</span>
            </div>
            <div className="flex justify-between items-center pb-3 border-b border-slate-800">
              <div>
                <p className="text-sm font-medium text-slate-200">Kedelai Edamame Premium</p>
                <p className="text-xs text-slate-500">Permintaan ekspor Jepang naik 12%</p>
              </div>
              <span className="text-emerald-400 font-bold text-sm">Match 85%</span>
            </div>
          </div>
        </div>

        {/* Weather & Failure Estimation */}
        <div className="bg-slate-900 border border-slate-800 rounded-2xl p-6">
          <h4 className="font-bold text-white mb-4 flex items-center gap-2">
            <CloudRain className="w-5 h-5 text-blue-400" /> Analisis Cuaca & Risiko
          </h4>
          <div className="flex items-end gap-4 mb-4">
            <div>
              <p className="text-xs text-slate-500 uppercase">Estimasi Risiko Gagal Panen Saat Ini</p>
              <div className="flex items-center gap-2 mt-1">
                <span className="text-3xl font-black text-emerald-400">1.2%</span>
                <span className="text-xs bg-emerald-500/10 text-emerald-400 px-2 py-1 rounded">Sangat Aman</span>
              </div>
            </div>
          </div>
          <p className="text-sm text-slate-400">
            Sistem irigasi optimal. AI menyarankan penambahan mulsa organik minggu depan untuk menjaga kelembapan tanah menyambut anomali panas (Heatwave minor) diprediksi tanggal 12 Juni.
          </p>
        </div>

        {/* Price Prediction */}
        <div className="bg-slate-900 border border-slate-800 rounded-2xl p-6 flex flex-col justify-between">
          <h4 className="font-bold text-white mb-2 flex items-center gap-2">
            <TrendingUp className="w-5 h-5 text-teal-400" /> Prediksi Harga Komoditas
          </h4>
          <div className="flex-1 flex flex-col justify-center">
            <p className="text-sm text-slate-400 mb-3">Tren Harga Beras Merah Organik (30 Hari Kedepan)</p>
            <div className="flex items-center gap-4">
               <div className="text-2xl font-bold text-white">Rp 29.500 <span className="text-sm text-emerald-400 font-normal">/kg</span></div>
               <div className="bg-emerald-500/10 border border-emerald-500/30 text-emerald-400 px-2 py-1 rounded text-xs font-bold">
                 +5.3% (Trend Naik)
               </div>
            </div>
            <div className="mt-4 h-16 w-full flex items-end gap-1">
              {[40, 45, 42, 50, 55, 60, 65, 75, 80, 85].map((h, i) => (
                <div key={i} className="flex-1 bg-teal-500/30 rounded-t-sm hover:bg-teal-400 transition-colors" style={{ height: `${h}%` }}></div>
              ))}
            </div>
          </div>
        </div>

      </div>
    </div>
  );
}


function CommunityView() {
  return (
    <div className="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
      
      {/* Community Header */}
      <div className="bg-slate-900 border border-slate-800 rounded-2xl p-6 lg:p-8 text-center md:text-left flex flex-col md:flex-row justify-between items-center gap-6">
        <div>
          <h3 className="text-2xl font-bold text-white mb-2">Terra Connect: Hub Petani Muda</h3>
          <p className="text-slate-400 text-sm max-w-2xl">
            Ruang kolaborasi generasi baru. Diskusikan harga, pelajari agroteknologi terbaru, temukan mentor, dan terhubung langsung dengan investor sosial (Impact Investors).
          </p>
        </div>
        <button className="bg-emerald-500 hover:bg-emerald-600 text-slate-950 font-bold px-6 py-3 rounded-xl transition-colors shrink-0 shadow-[0_0_20px_rgba(16,185,129,0.2)]">
          Buat Postingan Baru
        </button>
      </div>

      <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
        
        {/* Left Column: Forums & Discussions */}
        <div className="lg:col-span-2 space-y-6">
          <h4 className="text-white font-bold flex items-center gap-2 px-2">
            <MessageSquare className="w-5 h-5 text-emerald-400" /> Forum Diskusi Aktif
          </h4>
          
          <div className="space-y-4">
            <ForumPost 
              tag="Diskusi Harga" 
              tagColor="text-blue-400 bg-blue-500/10 border-blue-500/20"
              title="Waspada: Pengepul area Gianyar menekan harga jagung manis di bawah HPP."
              author="Bli Putu (Petani Millenial)"
              time="2 Jam yang lalu"
              replies={24}
            />
            <ForumPost 
              tag="Edukasi Teknologi" 
              tagColor="text-purple-400 bg-purple-500/10 border-purple-500/20"
              title="Cara integrasi sensor kelembapan tanah (IoT) murah meriah dengan Arduino untuk irigasi tetes."
              author="TechTani Bali"
              time="5 Jam yang lalu"
              replies={56}
            />
            <ForumPost 
              tag="Konsultasi Agronomis" 
              tagColor="text-emerald-400 bg-emerald-500/10 border-emerald-500/20"
              title="Tanya: Bercak coklat pada daun padi varietas lokal di fase vegetatif. Ada solusi organik?"
              author="Saraswati Agri"
              time="1 Hari yang lalu"
              replies={12}
            />
          </div>
        </div>

        {/* Right Column: Networking & Mentors */}
        <div className="space-y-6">
          
          <div className="bg-slate-900 border border-slate-800 rounded-2xl p-6">
            <h4 className="text-white font-bold mb-4 flex items-center gap-2">
              <BookOpen className="w-5 h-5 text-amber-400" /> Mentor & Expert
            </h4>
            <div className="space-y-4">
              <UserCard name="Dr. Ir. Wayan Suartika" role="Pakar Agronomi Unud" status="Available" />
              <UserCard name="Rina & Partners" role="Konsultan Bisnis Ekspor" status="Busy" />
            </div>
            <button className="w-full mt-4 text-sm text-emerald-400 hover:text-emerald-300 font-medium">Lihat Semua Mentor →</button>
          </div>

          <div className="bg-slate-900 border border-slate-800 rounded-2xl p-6 relative overflow-hidden">
            <div className="absolute top-0 right-0 p-4 opacity-5 pointer-events-none">
              <Target className="w-24 h-24" />
            </div>
            <h4 className="text-white font-bold mb-2 flex items-center gap-2 relative z-10">
              <Users className="w-5 h-5 text-teal-400" /> Investor Sosial & Buyer
            </h4>
            <p className="text-xs text-slate-400 mb-4 relative z-10">Koneksi langsung tanpa perantara.</p>
            <div className="space-y-3 relative z-10">
              <div className="bg-slate-950 p-3 rounded-lg border border-slate-800">
                <p className="text-sm font-bold text-slate-200">GreenFuture Capital</p>
                <p className="text-xs text-slate-500 mb-2">Mencari proyek padi regeneratif.</p>
                <button className="text-xs bg-emerald-500/10 text-emerald-400 px-3 py-1 rounded hover:bg-emerald-500/20 transition-colors">Ajukan Proposal</button>
              </div>
              <div className="bg-slate-950 p-3 rounded-lg border border-slate-800">
                <p className="text-sm font-bold text-slate-200">Bali Vegan Collective</p>
                <p className="text-xs text-slate-500 mb-2">Buyer tetap sayuran organik.</p>
                <button className="text-xs bg-teal-500/10 text-teal-400 px-3 py-1 rounded hover:bg-teal-500/20 transition-colors">Lihat Kebutuhan</button>
              </div>
            </div>
          </div>

        </div>
      </div>
    </div>
  );
}


function TraceabilityView({ isScanning }) {
  return (
    <div className="grid grid-cols-1 lg:grid-cols-3 gap-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
      
      {/* Left Column: Product Info & Map */}
      <div className="lg:col-span-2 space-y-6">
        
        {isScanning && (
          <div className="bg-slate-900 border border-emerald-500/50 rounded-2xl p-8 flex flex-col items-center justify-center text-center relative overflow-hidden">
            <div className="absolute inset-0 bg-emerald-500/5 animate-pulse"></div>
            <div className="w-48 h-48 border-2 border-emerald-500 rounded-xl relative flex items-center justify-center mb-4">
              <div className="absolute top-0 left-0 w-8 h-8 border-t-4 border-l-4 border-emerald-400 rounded-tl-xl"></div>
              <div className="absolute top-0 right-0 w-8 h-8 border-t-4 border-r-4 border-emerald-400 rounded-tr-xl"></div>
              <div className="absolute bottom-0 left-0 w-8 h-8 border-b-4 border-l-4 border-emerald-400 rounded-bl-xl"></div>
              <div className="absolute bottom-0 right-0 w-8 h-8 border-b-4 border-r-4 border-emerald-400 rounded-br-xl"></div>
              <QrCode className="w-20 h-20 text-emerald-500/50" />
              <div className="absolute top-1/2 left-0 right-0 h-0.5 bg-emerald-400 shadow-[0_0_10px_#34d399] animate-[scan_2s_ease-in-out_infinite]"></div>
            </div>
            <h3 className="text-xl font-bold text-emerald-400">Memindai Produk...</h3>
            <p className="text-sm text-slate-400 mt-2">Arahkan kamera ke QR Code pada kemasan</p>
          </div>
        )}

        <div className="bg-slate-900/50 border border-slate-800 rounded-2xl p-6 backdrop-blur-sm">
          <div className="flex justify-between items-start mb-6">
            <div>
              <h3 className="text-2xl font-bold text-white">{PRODUCT_DATA.name}</h3>
              <p className="text-slate-400 mt-1 flex items-center gap-2">
                <Map className="w-4 h-4" /> {PRODUCT_DATA.location}
              </p>
            </div>
            <div className="bg-emerald-500/10 border border-emerald-500/20 px-4 py-2 rounded-lg flex flex-col items-end">
              <span className="text-xs text-slate-400">Verifikasi Sistem</span>
              <span className="text-emerald-400 font-mono font-bold flex items-center gap-2">
                <CheckCircle2 className="w-4 h-4" /> VALID (TERRA-NET)
              </span>
            </div>
          </div>

          <div className="grid grid-cols-2 md:grid-cols-4 gap-4 mb-6">
            <InfoBox label="Petani Pengelola" value={PRODUCT_DATA.farmer} />
            <InfoBox label="Varietas" value={PRODUCT_DATA.variety} />
            <InfoBox label="Tanggal Panen" value={PRODUCT_DATA.harvestDate} />
            <InfoBox label="ID Batch" value={PRODUCT_DATA.id} isMono />
          </div>

          {/* GOOGLE MAPS INTEGRATION */}
          <div className="h-[300px] w-full rounded-xl overflow-hidden border border-slate-700 relative">
            <div className="absolute top-4 left-4 z-10 bg-slate-900/90 backdrop-blur border border-slate-700 px-4 py-2 rounded-lg shadow-lg">
              <p className="text-xs text-slate-400">Lokasi Asal (Geo-Tagged)</p>
              <p className="text-sm font-bold text-emerald-400">Sawah Subak Jatiluwih</p>
            </div>
            <iframe
              title="Google Maps Jatiluwih"
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3947.283151978281!2d115.1278144153073!3d-8.373294993976878!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2dd223594b2a3f73%3A0x6b77ecb465ab374b!2sJatiluwih%20Rice%20Terraces!5e0!3m2!1sen!2sid!4v1684000000000!5m2!1sen!2sid"
              width="100%"
              height="100%"
              style={{ border: 0, filter: 'invert(90%) hue-rotate(180deg) contrast(1.1) opacity(0.8)' }}
              allowFullScreen=""
              loading="lazy"
              referrerPolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>
      </div>

      {/* Right Column: Timeline & Blockchain */}
      <div className="space-y-6">
        <div className="bg-slate-900 border border-slate-800 rounded-2xl p-6">
          <h3 className="text-lg font-bold text-white mb-6 flex items-center gap-2">
            <Lock className="w-5 h-5 text-emerald-400" /> Jejak Imutabel (Blockchain)
          </h3>
          
          <div className="relative border-l-2 border-slate-700 ml-4 space-y-8">
            {TRACE_TIMELINE.map((step, idx) => (
              <div key={idx} className="relative pl-8">
                <div className={`absolute -left-[17px] top-1 w-8 h-8 rounded-full border-4 border-slate-900 flex items-center justify-center
                  ${idx === TRACE_TIMELINE.length - 1 ? 'bg-emerald-500 text-slate-900' : 'bg-slate-800 text-slate-400'}`}>
                  {step.icon}
                </div>
                <div>
                  <div className="flex justify-between items-end mb-1">
                    <h4 className="font-bold text-slate-200">{step.stage}</h4>
                    <span className="text-xs font-mono text-emerald-400 bg-emerald-500/10 px-2 py-0.5 rounded">{step.price}</span>
                  </div>
                  <p className="text-sm text-slate-400 mb-2">{step.actor} • {step.date}</p>
                  <div className="bg-slate-950 p-3 rounded-lg border border-slate-800 text-xs">
                    <p className="text-slate-500 mb-1">Status: <span className="text-slate-300">{step.status}</span></p>
                    <p className="text-slate-500 flex items-center justify-between">
                      Tx Hash: <span className="font-mono text-teal-400/70">{step.txHash}</span>
                      <CheckCircle2 className="w-3 h-3 text-teal-500" />
                    </p>
                  </div>
                </div>
              </div>
            ))}
          </div>
        </div>

        <div className="bg-slate-900 border border-slate-800 rounded-2xl p-6">
           <h3 className="text-sm font-bold text-slate-400 uppercase tracking-wider mb-4">Sertifikasi & Kredensial</h3>
           <div className="flex flex-wrap gap-2">
             {PRODUCT_DATA.certifications.map(cert => (
               <span key={cert} className="px-3 py-1 bg-slate-800 border border-slate-700 rounded-full text-xs text-slate-300 flex items-center gap-1">
                 <ShieldCheck className="w-3 h-3 text-emerald-400" /> {cert}
               </span>
             ))}
           </div>
        </div>
      </div>

    </div>
  );
}


function MarketView() {
  return (
    <div className="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
      
      {/* Live Ticker */}
      <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        {MARKET_PRICES.map((item, idx) => (
          <div key={idx} className="bg-slate-900 border border-slate-800 rounded-xl p-5 hover:border-emerald-500/50 transition-colors cursor-pointer group">
            <p className="text-slate-400 text-sm mb-2">{item.commodity}</p>
            <div className="flex justify-between items-end mb-3">
              <p className="text-2xl font-bold text-white group-hover:text-emerald-400 transition-colors">{item.price}</p>
              <span className={`text-sm font-medium ${item.trend.startsWith('+') ? 'text-emerald-400' : 'text-red-400'}`}>
                {item.trend}
              </span>
            </div>
            <div className="w-full bg-slate-800 rounded-full h-1.5 mb-1">
              <div className="bg-emerald-500 h-1.5 rounded-full" style={{ width: item.farmerMargin }}></div>
            </div>
            <p className="text-[10px] text-slate-500 uppercase">Margin Petani: {item.farmerMargin}</p>
          </div>
        ))}
      </div>

      {/* Margin Comparison Analytics */}
      <div className="bg-slate-900 border border-slate-800 rounded-2xl p-6 lg:p-8">
        <h3 className="text-xl font-bold text-white mb-2">Transparansi Distribusi Nilai Ekonomi</h3>
        <p className="text-slate-400 text-sm mb-8 max-w-3xl">
          Memecah asimetri informasi dengan menampilkan secara terbuka bagaimana harga terbentuk dari petani hingga ke rak supermarket, menghentikan spekulasi sepihak perantara.
        </p>

        <div className="space-y-6">
          <div>
            <div className="flex justify-between text-sm mb-2">
              <span className="font-bold text-slate-200">Beras Merah (Rp 28.000/kg di Ritel)</span>
            </div>
            <div className="flex h-8 rounded-lg overflow-hidden w-full text-xs font-bold text-slate-900 text-center leading-8 border border-slate-700">
              <div style={{ width: '53%' }} className="bg-emerald-500 relative group">
                53% (Petani)
                <div className="absolute hidden group-hover:block bottom-full left-1/2 -translate-x-1/2 mb-2 p-2 bg-black text-white text-xs rounded border border-slate-700 z-10 w-max">Rp 15.000</div>
              </div>
              <div style={{ width: '15%' }} className="bg-teal-500 relative group">
                15% (Dist)
                <div className="absolute hidden group-hover:block bottom-full left-1/2 -translate-x-1/2 mb-2 p-2 bg-black text-white text-xs rounded border border-slate-700 z-10 w-max">Rp 4.000</div>
              </div>
              <div style={{ width: '32%' }} className="bg-slate-400 relative group">
                32% (Ritel)
                <div className="absolute hidden group-hover:block bottom-full left-1/2 -translate-x-1/2 mb-2 p-2 bg-black text-white text-xs rounded border border-slate-700 z-10 w-max">Rp 9.000</div>
              </div>
            </div>
          </div>
          
          <div>
            <div className="flex justify-between text-sm mb-2">
              <span className="font-bold text-slate-200">Jagung Manis (Rp 8.000/kg di Ritel)</span>
            </div>
            <div className="flex h-8 rounded-lg overflow-hidden w-full text-xs font-bold text-slate-900 text-center leading-8 border border-slate-700">
              <div style={{ width: '60%' }} className="bg-emerald-500 relative group">60% (Petani)</div>
              <div style={{ width: '20%' }} className="bg-teal-500 relative group">20% (Dist)</div>
              <div style={{ width: '20%' }} className="bg-slate-400 relative group">20% (Ritel)</div>
            </div>
          </div>
        </div>

        <div className="mt-8 bg-emerald-500/10 border border-emerald-500/20 p-4 rounded-xl flex items-start gap-4">
          <ShieldCheck className="w-6 h-6 text-emerald-400 shrink-0" />
          <p className="text-sm text-emerald-100/80 leading-relaxed">
            <strong className="text-emerald-400">Analisis Sistem:</strong> Nilai tawar petani berada pada rata-rata yang sehat. Distribusi yang dicatat dalam blockchain mengunci margin minimum petani pada 50% untuk komoditas utama, mencegah permainan harga tengkulak.
          </p>
        </div>
      </div>
    </div>
  );
}


function ContractView() {
  return (
    <div className="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
      
      <div className="bg-slate-900 border border-slate-800 rounded-2xl p-6 lg:p-8">
        <div className="flex flex-col lg:flex-row justify-between items-start lg:items-center mb-8 gap-4">
          <div>
            <h3 className="text-2xl font-bold text-white mb-2">Kontrak Cerdas Aktif</h3>
            <p className="text-slate-400 text-sm">Kesepakatan digital tak terbantahkan. Dana ditahan dalam Escrow hingga syarat terpenuhi.</p>
          </div>
          <button className="bg-emerald-500 hover:bg-emerald-600 text-slate-950 font-bold px-4 py-2.5 rounded-xl transition-colors flex items-center gap-2">
            <Wallet className="w-4 h-4" /> Buat Kontrak Baru
          </button>
        </div>

        <div className="space-y-4">
          {CONTRACTS.map((contract, idx) => (
            <div key={idx} className="bg-slate-950 border border-slate-800 rounded-xl p-5 flex flex-col md:flex-row justify-between items-start md:items-center gap-4 hover:border-emerald-500/30 transition-colors">
              <div className="flex items-center gap-4">
                <div className={`p-3 rounded-xl ${contract.status.includes('Selesai') ? 'bg-teal-500/20 text-teal-400' : 'bg-yellow-500/20 text-yellow-400'}`}>
                  <FileText className="w-6 h-6" />
                </div>
                <div>
                  <h4 className="font-bold text-white text-lg">{contract.buyer}</h4>
                  <p className="text-sm text-slate-400 flex items-center gap-2">
                    ID: <span className="font-mono text-xs">{contract.id}</span> • Volume: {contract.volume}
                  </p>
                </div>
              </div>
              
              <div className="flex flex-col md:items-end w-full md:w-auto">
                <p className="text-xl font-bold text-emerald-400 mb-1">{contract.value}</p>
                <div className="flex items-center gap-2">
                  <span className={`text-xs px-2 py-1 rounded border ${contract.status.includes('Selesai') ? 'bg-teal-500/10 border-teal-500/30 text-teal-400' : 'bg-yellow-500/10 border-yellow-500/30 text-yellow-400'}`}>
                    {contract.status}
                  </span>
                  <span className="text-xs text-slate-500">Batas Waktu: {contract.lockDate}</span>
                </div>
              </div>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}


function InsuranceView() {
  return (
    <div className="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
      
      {/* Sensor Data Status */}
      <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
        <div className="bg-slate-900 border border-slate-800 rounded-xl p-5 flex items-center gap-4">
          <div className="w-12 h-12 bg-blue-500/10 rounded-full flex items-center justify-center border border-blue-500/30">
            <Droplets className="w-6 h-6 text-blue-400" />
          </div>
          <div>
            <p className="text-xs text-slate-400 uppercase">Curah Hujan (IoT)</p>
            <p className="text-xl font-bold text-white">45 mm <span className="text-sm font-normal text-slate-500">/minggu</span></p>
          </div>
        </div>
        <div className="bg-slate-900 border border-slate-800 rounded-xl p-5 flex items-center gap-4">
          <div className="w-12 h-12 bg-orange-500/10 rounded-full flex items-center justify-center border border-orange-500/30">
            <Sun className="w-6 h-6 text-orange-400" />
          </div>
          <div>
            <p className="text-xs text-slate-400 uppercase">Suhu Lahan (Rata-rata)</p>
            <p className="text-xl font-bold text-white">28°C <span className="text-sm font-normal text-emerald-500">Normal</span></p>
          </div>
        </div>
        <div className="bg-slate-900 border border-slate-800 rounded-xl p-5 flex items-center gap-4">
          <div className="w-12 h-12 bg-teal-500/10 rounded-full flex items-center justify-center border border-teal-500/30">
            <Wind className="w-6 h-6 text-teal-400" />
          </div>
          <div>
            <p className="text-xs text-slate-400 uppercase">Kelembapan Udara</p>
            <p className="text-xl font-bold text-white">72%</p>
          </div>
        </div>
      </div>

      <div className="bg-slate-900 border border-slate-800 rounded-2xl p-6 lg:p-8">
        <div className="flex justify-between items-center mb-6">
          <h3 className="text-xl font-bold text-white">Polis Asuransi Parametrik (Aktif)</h3>
          <span className="bg-emerald-500/10 text-emerald-400 px-3 py-1 text-sm font-bold rounded-full border border-emerald-500/30 flex items-center gap-2">
             <CheckCircle2 className="w-4 h-4"/> Terlindungi
          </span>
        </div>

        <div className="bg-slate-950 rounded-xl p-6 border border-slate-800 relative overflow-hidden">
          <div className="absolute top-0 right-0 p-8 opacity-5 pointer-events-none">
             <ShieldCheck className="w-32 h-32" />
          </div>
          
          <div className="grid grid-cols-1 md:grid-cols-2 gap-8 relative z-10">
            <div>
              <p className="text-slate-400 text-sm mb-1">Nomor Kontrak Polis (Blockchain)</p>
              <p className="font-mono text-teal-400 text-sm mb-6">0x8a92f...c311b (Jasindo Agri)</p>
              
              <p className="text-slate-400 text-sm mb-1">Lahan Terlindungi</p>
              <p className="text-white font-bold text-lg mb-6">1.5 Hektar (Subak Jatiluwih)</p>
            </div>
            
            <div>
              <p className="text-slate-400 text-sm mb-1">Pemicu Klaim Otomatis (Trigger)</p>
              <ul className="space-y-2 mt-2">
                <li className="flex items-center gap-2 text-sm text-slate-300">
                  <AlertCircle className="w-4 h-4 text-red-400" /> Curah hujan &lt; 10mm selama 30 hari
                </li>
                <li className="flex items-center gap-2 text-sm text-slate-300">
                  <AlertCircle className="w-4 h-4 text-red-400" /> Serangan Hama (Laporan &gt; 30% area terverifikasi)
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
}


function DistributorShipmentsView() {
  return (
    <div className="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
      <div className="bg-slate-900 border border-teal-500/30 rounded-2xl p-6">
        <h3 className="text-lg font-bold text-white mb-4 flex items-center gap-2">
          <Truck className="w-5 h-5 text-teal-400" /> Pengiriman Aktif & Log Rantai Dingin IoT
        </h3>
        <p className="text-slate-400 text-sm mb-6">
          Sebagai mitra distributor, log perjalanan dan parameter sensor IoT truk pengirim Anda secara otomatis merekam data langsung ke smart contract blockchain TERRA untuk asuransi & escrow.
        </p>

        <div className="grid grid-cols-1 md:grid-cols-3 gap-4 mb-6">
          <div className="bg-slate-950 p-4 rounded-xl border border-slate-800">
            <span className="text-xs text-slate-500">Suhu Kontainer Terkini</span>
            <p className="text-xl font-bold text-emerald-400 mt-1">4.2°C <span className="text-xs bg-emerald-500/10 px-2 py-0.5 rounded ml-2">Stabil</span></p>
          </div>
          <div className="bg-slate-950 p-4 rounded-xl border border-slate-800">
            <span className="text-xs text-slate-500">Status GPS Lokasi</span>
            <p className="text-xl font-bold text-white mt-1">Mengwi, Badung</p>
          </div>
          <div className="bg-slate-950 p-4 rounded-xl border border-slate-800">
            <span className="text-xs text-slate-500">Node Blockchain Validator</span>
            <p className="text-xl font-bold text-teal-400 mt-1">0x3e2b...d5f3</p>
          </div>
        </div>

        <div className="border border-slate-800 rounded-xl p-4 bg-slate-950 space-y-4">
          <div className="flex justify-between items-center pb-2 border-b border-slate-800/60">
            <span className="text-sm font-bold text-slate-300">Tugas Pengiriman #TR-8891A</span>
            <span className="text-xs bg-yellow-500/15 text-yellow-400 border border-yellow-500/30 px-3 py-1 rounded-full">Dalam Transit</span>
          </div>
          <div className="text-sm text-slate-400 space-y-2">
            <p><strong>Asal:</strong> Subak Jatiluwih, Tabanan</p>
            <p><strong>Tujuan:</strong> FreshMarket Denpasar, Bali</p>
            <p><strong>Kargo:</strong> Beras Merah Organik Premium (2 Ton)</p>
          </div>
          <button className="w-full bg-emerald-500 hover:bg-emerald-600 text-slate-950 font-bold py-2.5 rounded-xl text-sm transition-colors mt-2">
            Verifikasi Tiba di Tujuan (Lepas Dana Escrow)
          </button>
        </div>
      </div>
    </div>
  );
}


function GovernmentMacroView() {
  return (
    <div className="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
      
      {/* Gov Metrics Grid */}
      <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
        <div className="bg-slate-900 border border-indigo-500/30 rounded-xl p-5">
          <span className="text-slate-500 text-xs uppercase font-bold tracking-wider">Stok Pangan Beras Merah</span>
          <p className="text-2xl font-black text-white mt-2">412.5 Ton</p>
          <span className="text-emerald-400 text-xs mt-1 block">✓ Cadangan Aman</span>
        </div>
        <div className="bg-slate-900 border border-indigo-500/30 rounded-xl p-5">
          <span className="text-slate-500 text-xs uppercase font-bold tracking-wider">Kepatuhan Low Carbon (ESG)</span>
          <p className="text-2xl font-black text-white mt-2">91.4%</p>
          <span className="text-emerald-400 text-xs mt-1 block">↑ Naik 3% bulan ini</span>
        </div>
        <div className="bg-slate-900 border border-indigo-500/30 rounded-xl p-5">
          <span className="text-slate-500 text-xs uppercase font-bold tracking-wider">Total Kredit Disalurkan</span>
          <p className="text-2xl font-black text-white mt-2">Rp 4.2 Miliar</p>
          <span className="text-teal-400 text-xs mt-1 block">NPL: 0.1% (Sangat Sehat)</span>
        </div>
        <div className="bg-slate-900 border border-indigo-500/30 rounded-xl p-5">
          <span className="text-slate-500 text-xs uppercase font-bold tracking-wider">Peta Anomali Distribusi</span>
          <p className="text-2xl font-black text-red-400 mt-2">2 Titik</p>
          <span className="text-red-400 text-xs mt-1 block">⚠ Investigasi Lapangan</span>
        </div>
      </div>

      <div className="bg-slate-900 border border-slate-800 rounded-2xl p-6">
        <h3 className="text-lg font-bold text-white mb-2 flex items-center gap-2">
          <Building2 className="w-5 h-5 text-indigo-400" /> Analisis Peta Risiko Pertanian & Cuaca Makro (Dinas RI)
        </h3>
        <p className="text-slate-400 text-sm mb-6">
          Menggunakan satelit dan jaringan sensor IoT TERRA-NET di seluruh subak Bali untuk mengidentifikasi krisis air atau serangan hama sebelum meluas.
        </p>

        <div className="bg-slate-950 p-4 rounded-xl border border-slate-800 space-y-4">
          <div className="flex justify-between items-center text-sm">
            <span className="font-bold text-slate-300">Deteksi Risiko Kekeringan Musiman (Tabanan - Bali)</span>
            <span className="bg-indigo-500/10 text-indigo-400 px-3 py-1 rounded border border-indigo-500/30 text-xs">Aman</span>
          </div>
          <p className="text-xs text-slate-400">
            Cadangan air subak termonitor melalui satelit sentinel-2 menunjukkan indeks kerapatan vegetasi (NDVI) stabil di angka 0.72. Kebijakan pembatasan air sawah belum perlu diaktifkan.
          </p>
        </div>
      </div>
    </div>
  );
}


function GovernmentSubsidiesView() {
  return (
    <div className="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
      <div className="bg-slate-900 border border-slate-800 rounded-2xl p-6">
        <h3 className="text-lg font-bold text-white mb-2">Evaluasi Kredit & Penyaluran Subsidi Otomatis</h3>
        <p className="text-slate-400 text-sm mb-6">
          Sistem TERRA mendigitalisasi subsidi langsung tunai (SLT) dan alokasi pupuk bersubsidi menggunakan basis data empiris *TerraScore*. Petani muda berprestasi menerima persetujuan otomatis.
        </p>

        <div className="space-y-4">
          <div className="p-4 bg-slate-950 rounded-xl border border-slate-800 flex justify-between items-center flex-wrap gap-4">
            <div>
              <p className="text-sm font-bold text-white">I Komang Adi Wijendra (Subak Jatiluwih)</p>
              <p className="text-xs text-slate-500 mt-1">TerraScore: 785 (Excellent) • Praktik Berkelanjutan: SRI Organik (Eco-Score 94)</p>
            </div>
            <div className="flex items-center gap-3">
              <span className="bg-emerald-500/10 text-emerald-400 border border-emerald-500/20 px-3 py-1 rounded text-xs font-bold">Lolos Kualifikasi Subsidi</span>
              <button className="bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-1.5 px-3 rounded-lg text-xs transition-colors">
                Kirim Token Pupuk RI
              </button>
            </div>
          </div>
          
          <div className="p-4 bg-slate-950 rounded-xl border border-slate-800 flex justify-between items-center flex-wrap gap-4">
            <div>
              <p className="text-sm font-bold text-white">Ni Kadek Sonia Karista (Subak Gianyar)</p>
              <p className="text-xs text-slate-500 mt-1">TerraScore: 742 (Good) • Praktik Berkelanjutan: Rotasi Sayuran (Eco-Score 88)</p>
            </div>
            <div className="flex items-center gap-3">
              <span className="bg-emerald-500/10 text-emerald-400 border border-emerald-500/20 px-3 py-1 rounded text-xs font-bold">Lolos Kualifikasi Subsidi</span>
              <button className="bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-1.5 px-3 rounded-lg text-xs transition-colors">
                Kirim Token Pupuk RI
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
}


function KonsumenPublicView() {
  return (
    <div className="max-w-md mx-auto space-y-6 animate-in fade-in duration-500 pb-20">
      
      {/* Consumer mobile viewport emulation border */}
      <div className="bg-slate-900 border-4 border-slate-800 rounded-[32px] overflow-hidden shadow-2xl relative">
        <div className="absolute top-0 inset-x-0 h-4 bg-slate-800 flex items-center justify-center">
          <div className="w-16 h-3.5 bg-slate-950 rounded-full"></div>
        </div>
        
        {/* Mobile Header */}
        <div className="bg-slate-900 p-4 pt-6 border-b border-slate-800/80 flex items-center justify-between">
          <div className="flex items-center gap-2">
            <div className="w-6 h-6 rounded-lg bg-emerald-500/20 flex items-center justify-center border border-emerald-500/30">
              <Cpu className="text-emerald-400 w-3.5 h-3.5" />
            </div>
            <span className="text-xs font-bold text-white tracking-widest">TERRA AUTHENTIC</span>
          </div>
          <span className="bg-emerald-500/10 text-emerald-400 border border-emerald-500/20 px-2 py-0.5 rounded-full text-[9px] font-bold">
            Verifikasi Blockchain
          </span>
        </div>

        {/* Mobile Content (Scrollable emulation) */}
        <div className="p-4 space-y-6 max-h-[600px] overflow-y-auto custom-scrollbar bg-slate-950 text-slate-300">
          
          {/* Main Product Title card */}
          <div className="text-center pb-4 border-b border-slate-900">
            <span className="text-[10px] text-teal-400 font-bold uppercase tracking-widest">Sertifikat Ketertelusuran</span>
            <h2 className="text-xl font-bold text-white mt-1">{PRODUCT_DATA.name}</h2>
            <p className="text-xs text-slate-500 mt-1">ID Batch: {PRODUCT_DATA.id}</p>
          </div>

          {/* Farmer Bio / Meet Your Farmer */}
          <div className="bg-slate-900 p-4 rounded-2xl border border-slate-800">
            <h4 className="text-xs font-bold text-white mb-3 uppercase tracking-wider text-teal-400">Temui Petani Anda</h4>
            <div className="flex items-center gap-3 mb-3">
              <div className="w-12 h-12 bg-gradient-to-tr from-emerald-500 to-teal-400 rounded-full flex items-center justify-center font-bold text-slate-950">
                AW
              </div>
              <div>
                <p className="text-sm font-bold text-white">{PRODUCT_DATA.farmer}</p>
                <p className="text-[10px] text-slate-500">{PRODUCT_DATA.location}</p>
              </div>
            </div>
            <p className="text-xs text-slate-400 leading-relaxed">
              "Kami mengelola sawah subak pusaka warisan leluhur di Tabanan menggunakan metode organik. Melalui TERRA, kami menjamin beras ini diproduksi bebas pestisida kimia serta adil bagi bumi."
            </p>
          </div>

          {/* On-Chain Journey Timeline */}
          <div className="space-y-4">
            <h4 className="text-xs font-bold text-white uppercase tracking-wider text-teal-400">Jalur Distribusi & Harga Transparansi</h4>
            <div className="border-l border-slate-800 ml-3 space-y-4">
              <PublicTimelineStep stage="Panen di Sawah" actor="Adi Wijendra" price="Rp 15.000/kg" date="24 Mei 2026" />
              <PublicTimelineStep stage="Pengemasan Organik" actor="Kop. Tani Harapan" price="Rp 17.500/kg" date="26 Mei 2026" />
              <PublicTimelineStep stage="Logistik Hijau" actor="Bali Agro Logistics" price="Rp 21.000/kg" date="28 Mei 2026" />
              <PublicTimelineStep stage="Toko Ritel" actor="FreshMarket Denpasar" price="Rp 28.000/kg" date="30 Mei 2026" />
            </div>
          </div>

          {/* Ecological Footprint & Transparency details requested */}
          <div className="bg-slate-900 p-4 rounded-2xl border border-slate-800 space-y-3">
            <h4 className="text-xs font-bold text-white uppercase tracking-wider text-teal-400">Fakta Hulu & Dampak Ekologi</h4>
            <div className="grid grid-cols-2 gap-2 text-xs">
              <div className="bg-slate-950 p-2.5 rounded-xl">
                <span className="text-slate-500 text-[10px]">Metode Budidaya</span>
                <p className="font-bold text-white mt-0.5">{PRODUCT_DATA.cultivationMethod}</p>
              </div>
              <div className="bg-slate-950 p-2.5 rounded-xl">
                <span className="text-slate-500 text-[10px]">Nutrisi & Pupuk</span>
                <p className="font-bold text-white mt-0.5">{PRODUCT_DATA.fertilizer}</p>
              </div>
              <div className="bg-slate-950 p-2.5 rounded-xl">
                <span className="text-slate-500 text-[10px]">Jejak Karbon</span>
                <p className="font-bold text-emerald-400 mt-0.5">{PRODUCT_DATA.carbonOffset}</p>
              </div>
              <div className="bg-slate-950 p-2.5 rounded-xl">
                <span className="text-slate-500 text-[10px]">Efisiensi Irigasi</span>
                <p className="font-bold text-blue-400 mt-0.5">{PRODUCT_DATA.waterEfficiency}</p>
              </div>
            </div>
          </div>

          {/* Map Location Preview */}
          <div className="h-[150px] w-full rounded-xl overflow-hidden border border-slate-800">
            <iframe
              title="Consumer Public Map"
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3947.283151978281!2d115.1278144153073!3d-8.373294993976878!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2dd223594b2a3f73%3A0x6b77ecb465ab374b!2sJatiluwih%20Rice%20Terraces!5e0!3m2!1sen!2sid!4v1684000000000!5m2!1sen!2sid"
              width="100%"
              height="100%"
              style={{ border: 0, filter: 'invert(90%) hue-rotate(180deg) contrast(1.1) opacity(0.8)' }}
              allowFullScreen=""
              loading="lazy"
            ></iframe>
          </div>

        </div>

        {/* Mobile footer */}
        <div className="bg-slate-900 p-4 text-center border-t border-slate-800 text-[10px] text-slate-500">
          TERRA Trust Engine • Didukung Teknologi Smart Contract Solusi Nasional
        </div>
      </div>

      <div className="text-center">
        <p className="text-xs text-slate-500">
          Simulasi di atas menunjukkan visualisasi responsif yang diakses konsumen melalui browser seluler mereka segera setelah memindai label QR pada produk ritel.
        </p>
      </div>

    </div>
  );
}


function PublicTimelineStep({ stage, actor, price, date }) {
  return (
    <div className="relative pl-6 pb-4">
      <div className="absolute -left-1.5 top-1.5 w-3 h-3 rounded-full bg-emerald-400 border-2 border-slate-950"></div>
      <div className="flex justify-between items-start text-xs">
        <div>
          <p className="font-bold text-white">{stage}</p>
          <p className="text-slate-500 text-[10px]">{actor} • {date}</p>
        </div>
        <span className="bg-slate-900 border border-slate-800 text-teal-400 px-2 py-0.5 rounded font-mono text-[10px]">
          {price}
        </span>
      </div>
    </div>
  );
}

function NavItem({ icon, label, active, onClick }) {
  return (
    <button 
      onClick={onClick}
      className={`w-full flex items-center gap-3 px-4 py-3 rounded-xl transition-all duration-200 text-sm font-medium
        ${active 
          ? 'bg-emerald-500/10 text-emerald-400 border border-emerald-500/20 shadow-[inset_4px_0_0_#10b981]' 
          : 'text-slate-400 hover:bg-slate-800 hover:text-slate-200 border border-transparent'}`}
    >
      {React.cloneElement(icon, { className: "w-5 h-5" })}
      {label}
    </button>
  );
}

function MobileNavItem({ icon, label, active, onClick }) {
  return (
    <button 
      onClick={onClick}
      className={`flex flex-col items-center justify-center p-2 min-w-[64px] rounded-xl transition-all duration-200
        ${active 
          ? 'text-emerald-400' 
          : 'text-slate-500 hover:text-slate-300'}`}
    >
      <div className={`mb-1 p-1.5 rounded-lg ${active ? 'bg-emerald-500/20' : 'bg-transparent'}`}>
        {React.cloneElement(icon, { className: "w-5 h-5" })}
      </div>
      <span className="text-[10px] font-medium">{label}</span>
    </button>
  );
}

function InfoBox({ label, value, isMono }) {
  return (
    <div className="bg-slate-950 p-4 rounded-xl border border-slate-800">
      <p className="text-xs text-slate-500 mb-1">{label}</p>
      <p className={`font-medium text-slate-200 ${isMono ? 'font-mono text-sm text-teal-400 truncate' : ''}`}>
        {value}
      </p>
    </div>
  );
}

function StatBar({ label, value, color, desc }) {
  return (
    <div>
      <div className="flex justify-between items-end mb-2">
        <span className="text-sm font-bold text-slate-200">{label}</span>
        <span className={`text-sm font-black ${color.replace('bg-', 'text-')}`}>{value}</span>
      </div>
      <div className="w-full bg-slate-800 rounded-full h-2 mb-1 overflow-hidden">
        <div className={`h-full rounded-full ${color}`} style={{ width: value }}></div>
      </div>
      <p className="text-[10px] text-slate-500">{desc}</p>
    </div>
  );
}

function InfoCard({ icon, title, value, sub }) {
  return (
    <div className="bg-slate-950 p-4 rounded-xl border border-slate-800 flex flex-col justify-center">
      <div className="flex items-center gap-2 mb-2">
        {icon}
        <span className="text-xs text-slate-400 font-medium">{title}</span>
      </div>
      <p className="text-sm font-bold text-white mb-1">{value}</p>
      <p className="text-[10px] text-slate-500 uppercase">{sub}</p>
    </div>
  );
}

function ForumPost({ tag, tagColor, title, author, time, replies }) {
  return (
    <div className="bg-slate-950 border border-slate-800 rounded-xl p-4 hover:border-emerald-500/30 transition-colors cursor-pointer">
      <div className="flex justify-between items-start mb-2">
        <span className={`text-[10px] font-bold px-2 py-0.5 rounded border ${tagColor}`}>
          {tag}
        </span>
        <span className="text-xs text-slate-500">{time}</span>
      </div>
      <h5 className="text-slate-200 font-medium mb-3 text-sm leading-relaxed">{title}</h5>
      <div className="flex justify-between items-center text-xs text-slate-500">
        <span>Oleh: <span className="text-slate-300">{author}</span></span>
        <span className="flex items-center gap-1"><MessageSquare className="w-3 h-3" /> {replies} Balasan</span>
      </div>
    </div>
  );
}

function UserCard({ name, role, status }) {
  return (
    <div className="flex items-center justify-between p-3 bg-slate-950 border border-slate-800 rounded-xl">
      <div className="flex items-center gap-3">
        <div className="w-10 h-10 rounded-full bg-slate-800 flex items-center justify-center text-slate-300 font-bold border border-slate-700">
          {name.charAt(0)}
        </div>
        <div>
          <p className="text-sm font-bold text-slate-200">{name}</p>
          <p className="text-xs text-slate-500">{role}</p>
        </div>
      </div>
      <div className={`px-2 py-1 rounded text-[10px] font-bold border ${status === 'Available' ? 'bg-emerald-500/10 text-emerald-400 border-emerald-500/20' : 'bg-slate-800 text-slate-400 border-slate-700'}`}>
        {status}
      </div>
    </div>
  );
}
