import React, { useState, useEffect } from 'react';
import { 
  Camera, 
  Video, 
  MapPin, 
  Users, 
  Check, 
  Instagram, 
  Phone, 
  ChevronRight,
  Info
} from 'lucide-react';

// --- DATA ---
const PORTFOLIO_IMAGES = [
  "DSC01462.jpg",
  "DSC01497.jpg",
  "DSC04048.jpg",
  "DSC03181.jpg",
  "DSC07459.jpg",
  "DSC04089.jpg"
];

const PRICING = {
  personal: [
    {
      name: "Balada Essential",
      price: "500K",
      features: [
        "1 Graduate",
        "60 Minute Session",
        "1 Location",
        "20 Edited Photos",
        "Unlimited Shoots",
        "Session with Family & Friend",
        "All Soft File on Google Drive"
      ]
    },
    {
      name: "Balada Signature",
      price: "600K",
      isPopular: true,
      features: [
        "1 Graduate",
        "90 Minute Session",
        "1 Location",
        "30 Edited Photos",
        "Unlimited Shoots",
        "Session with Family & Friend",
        "All Soft File on Google Drive"
      ]
    },
    {
      name: "Balada Exclusive",
      price: "700K",
      features: [
        "1 Graduate",
        "120 Minute Session",
        "2 Locations",
        "50 Edited Photos",
        "Unlimited Shoots",
        "Session with Family & Friend",
        "All Soft File on Google Drive"
      ]
    }
  ],
  group: [
    {
      name: "Group A",
      price: "600K",
      features: [
        "Maximal 6 Graduates",
        "60 Minute Session",
        "1 Location",
        "40 Edited Photos",
        "Unlimited Shoots",
        "Group & Personal Photo Session",
        "All Soft File on Google Drive"
      ]
    },
    {
      name: "Group B",
      price: "800K",
      isPopular: true,
      features: [
        "Maximal 8 Graduates",
        "120 Minute Session",
        "2 Locations",
        "50 Edited Photos",
        "Unlimited Shoots",
        "Group & Personal Photo Session",
        "All Soft File on Google Drive"
      ]
    }
  ],
  video: [
    {
      name: "Video Grad",
      price: "500K",
      features: [
        "Include Family Session",
        "1 Location",
        "60 Minute Video Shooting",
        "Video Editing 1 Minute",
        "Cinematic Color Grading",
        "Free Choice of Backsound"
      ]
    }
  ]
};

const ADD_ONS = [
  { name: "Extra Person (Outdoor)", price: "IDR 80K", note: "Group Only" },
  { name: "Extra Time (Personal, Couple)", price: "IDR 100K", note: "/ 30 Menit" },
  { name: "Extra Time (Group)", price: "IDR 120K", note: "/ 30 Menit" },
  { name: "Extra Edit", price: "IDR 50K", note: "/ 10 Foto" }
];

const TERMS = [
  "File original akan dikirim setelah kamu melakukan pelunasan maksimal H+1.",
  "Silahkan download semua filenya dari Google Drive, karena file tidak akan disimpan secara permanen dan dapat dihapus setelah beberapa waktu.",
  "Lalu pilih foto terbaik menurutmu yang akan diedit setelah link Google Drive kamu terima.",
  "Proses editing foto 3-7 hari kerja dan video 15 hari kerja.",
  "Proses editing foto Same Day Edit 1x24 Jam setelah list foto dikirim."
];

// --- COMPONENTS ---

const Navbar = () => {
  const [scrolled, setScrolled] = useState(false);

  useEffect(() => {
    const handleScroll = () => setScrolled(window.scrollY > 50);
    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  }, []);

  return (
    <nav className={`fixed w-full z-50 transition-all duration-300 ${scrolled ? 'bg-[#050B14]/90 backdrop-blur-md py-4 border-b border-[#0F172A] shadow-sm' : 'bg-transparent py-6'}`}>
      <div className="container mx-auto px-6 md:px-12 flex justify-between items-center">
        <h1 className="text-xl md:text-2xl font-bold text-white tracking-widest font-sans">BALADA <span className="text-[#38BDF8]">CERITA</span></h1>
        <div className="hidden md:flex gap-8 text-sm font-semibold text-slate-300 uppercase tracking-wide">
          <a href="#portfolio" className="hover:text-[#38BDF8] transition-colors">Portofolio</a>
          <a href="#packages" className="hover:text-[#38BDF8] transition-colors">Paket & Harga</a>
          <a href="#terms" className="hover:text-[#38BDF8] transition-colors">Syarat & Ketentuan</a>
        </div>
        <a href="https://wa.me/6285373863898" target="_blank" rel="noreferrer" className="bg-[#0284C7] hover:bg-[#0369A1] text-white px-6 py-2.5 rounded text-sm font-bold tracking-wider transition-all shadow-lg shadow-[#0284C7]/20">
          BOOK NOW
        </a>
      </div>
    </nav>
  );
};

const Hero = () => (
  <header className="relative min-h-screen flex items-center justify-center overflow-hidden bg-[#030712]">
    {/* Background Image & Overlay */}
    <div className="absolute inset-0 z-0">
      <img 
        src="https://images.unsplash.com/photo-1523050854058-8df90110c9f1?auto=format&fit=crop&q=80&w=2000" 
        alt="Graduation Background" 
        className="w-full h-full object-cover object-center opacity-25 mix-blend-luminosity"
      />
      <div className="absolute inset-0 bg-gradient-to-t from-[#030712] via-[#050B14]/80 to-[#0F172A]/40"></div>
    </div>
    
    {/* Content */}
    <div className="relative z-10 text-center px-6 max-w-4xl mx-auto mt-20">
      <h2 className="text-[#38BDF8] font-bold tracking-[0.3em] uppercase text-xs md:text-sm mb-6 animate-fade-in-up">Graduation Photography</h2>
      <h1 className="text-5xl md:text-7xl font-bold font-sans text-white mb-6 leading-tight tracking-tight animate-fade-in-up" style={{ animationDelay: '0.1s' }}>
        Abadikan Momen <br className="hidden md:block"/> Paling Berharga
      </h1>
      <p className="text-slate-300 text-lg md:text-xl mb-10 max-w-2xl mx-auto font-medium leading-relaxed animate-fade-in-up" style={{ animationDelay: '0.2s' }}>
        Mari berhubung dan bercerita di Balada Cerita. Kami hadir untuk membekukan senyum kelulusanmu dalam bingkai yang elegan dan tak lekang oleh waktu.
      </p>
      <div className="flex flex-col sm:flex-row gap-4 justify-center items-center animate-fade-in-up" style={{ animationDelay: '0.3s' }}>
        <a href="#packages" className="bg-[#0284C7] hover:bg-[#0369A1] text-white px-8 py-4 rounded font-bold tracking-wide transition-all w-full sm:w-auto text-center flex items-center justify-center gap-2 shadow-lg shadow-[#0284C7]/30">
          LIHAT DAFTAR HARGA <ChevronRight size={18} />
        </a>
        <a href="#portfolio" className="border-2 border-[#1E293B] hover:border-[#38BDF8] hover:text-[#38BDF8] text-white px-8 py-4 rounded font-bold tracking-wide transition-all w-full sm:w-auto text-center bg-[#050B14]/50 backdrop-blur-sm">
          LIHAT PORTOFOLIO
        </a>
      </div>
    </div>
  </header>
);

const Portfolio = () => (
  <section id="portfolio" className="py-24 bg-[#030712] text-white border-t border-[#0F172A]">
    <div className="container mx-auto px-6 md:px-12">
      <div className="flex flex-col md:flex-row justify-between items-end mb-16 gap-6">
        <div>
          <h2 className="text-[#38BDF8] text-sm font-bold tracking-[0.2em] uppercase mb-3">Our Masterpieces</h2>
          <h3 className="text-4xl font-bold font-sans tracking-tight">Karya Terbaru Kami</h3>
        </div>
        <a 
          href="https://instagram.com/baladaceritaa" 
          target="_blank" 
          rel="noreferrer"
          className="flex items-center gap-2 text-sm font-bold text-slate-300 hover:text-[#38BDF8] transition-colors group"
        >
          <Instagram size={20} className="group-hover:text-[#38BDF8] transition-colors" />
          LIHAT LEBIH BANYAK DI @BALADACERITAA
        </a>
      </div>
      
      {/* Grid Portofolio ala Feed Instagram */}
      <div className="grid grid-cols-2 md:grid-cols-3 gap-1 sm:gap-4 relative group/grid">
        {PORTFOLIO_IMAGES.map((src, index) => (
          <a 
            key={index}
            href="https://instagram.com/baladaceritaa"
            target="_blank"
            rel="noreferrer"
            className="group/item relative overflow-hidden aspect-square bg-[#0F172A] cursor-pointer"
          >
            <img 
              src={src} 
              alt={`Portfolio ${index + 1}`} 
              className="w-full h-full object-cover transition-transform duration-700 group-hover/item:scale-105 opacity-90 group-hover/item:opacity-100 grayscale-[10%] group-hover/item:grayscale-0"
            />
            {/* Overlay Icon Instagram saat hover pada gambar */}
            <div className="absolute inset-0 bg-[#030712]/40 opacity-0 group-hover/item:opacity-100 transition-opacity duration-300 flex items-center justify-center">
              <Instagram size={32} className="text-white drop-shadow-md" />
            </div>
          </a>
        ))}
        
        {/* Tombol Overlay Tengah untuk Grid (Opsional, untuk ajakan tindakan kuat) */}
        <div className="absolute inset-0 pointer-events-none flex items-center justify-center opacity-0 group-hover/grid:opacity-100 transition-opacity duration-500 z-10">
            <a 
              href="https://instagram.com/baladaceritaa" 
              target="_blank" 
              rel="noreferrer"
              className="pointer-events-auto bg-[#050B14]/80 backdrop-blur-md border border-[#1E293B] text-white px-8 py-4 rounded font-bold tracking-wider hover:bg-[#0284C7] hover:border-[#0284C7] transition-all flex items-center gap-3 shadow-2xl scale-95 group-hover/grid:scale-100 duration-300"
            >
              <Instagram size={24} />
              Kunjungi Instagram Kami
            </a>
        </div>
      </div>
    </div>
  </section>
);

const PackageCard = ({ pkg }) => (
  <div className={`relative bg-[#050B14] rounded-xl p-8 border-2 ${pkg.isPopular ? 'border-[#38BDF8] shadow-[0_10px_40px_-15px_rgba(56,189,248,0.2)]' : 'border-[#1E293B]'} flex flex-col h-full transition-all hover:-translate-y-1 hover:shadow-xl duration-300`}>
    {pkg.isPopular && (
      <div className="absolute top-0 right-8 -translate-y-1/2 bg-[#38BDF8] text-[#030712] text-xs font-black uppercase tracking-widest py-1.5 px-4 rounded shadow-sm">
        Most Popular
      </div>
    )}
    
    <div className="mb-8 border-b border-[#1E293B] pb-6">
      <h4 className="text-xl font-bold text-white mb-3 uppercase tracking-wide">{pkg.name}</h4>
      <div className="flex items-baseline gap-1">
        <span className="text-sm font-bold text-slate-400">IDR</span>
        <span className="text-5xl font-black font-sans text-[#38BDF8] tracking-tighter">{pkg.price}</span>
      </div>
    </div>

    <ul className="flex-1 space-y-4 mb-8">
      {pkg.features.map((feature, i) => (
        <li key={i} className="flex items-start gap-3 text-slate-300 text-sm font-medium">
          <Check size={20} className="text-[#38BDF8] shrink-0" strokeWidth={3} />
          <span className="leading-tight">{feature}</span>
        </li>
      ))}
    </ul>

    <a href={`https://wa.me/6285373863898?text=Halo%20Balada%20Cerita,%20saya%20tertarik%20dengan%20paket%20${pkg.name}`} target="_blank" rel="noreferrer" className={`w-full py-3.5 rounded text-center text-sm font-bold tracking-wider transition-all ${pkg.isPopular ? 'bg-[#0284C7] hover:bg-[#0369A1] text-white' : 'bg-[#1E293B] hover:bg-[#334155] text-white'}`}>
      PILIH PAKET
    </a>
  </div>
);

const Pricing = () => {
  const [activeTab, setActiveTab] = useState('personal');

  const tabs = [
    { id: 'personal', label: 'PERSONAL', icon: <Camera size={18} /> },
    { id: 'group', label: 'GROUP', icon: <Users size={18} /> },
    { id: 'video', label: 'VIDEO', icon: <Video size={18} /> }
  ];

  return (
    <section id="packages" className="py-24 bg-[#030712] text-white border-t border-[#0F172A]">
      <div className="container mx-auto px-6 md:px-12">
        <div className="text-center mb-16">
          <h2 className="text-[#38BDF8] text-sm font-bold tracking-[0.2em] uppercase mb-3">Investasi Memori</h2>
          <h3 className="text-4xl font-bold font-sans tracking-tight">Pricelist 2026</h3>
        </div>

        {/* Custom Tabs */}
        <div className="flex justify-center mb-16">
          <div className="inline-flex bg-[#050B14] rounded p-1 border border-[#1E293B]">
            {tabs.map(tab => (
              <button
                key={tab.id}
                onClick={() => setActiveTab(tab.id)}
                className={`flex items-center gap-2 px-8 py-3 rounded text-sm font-bold tracking-wider transition-all duration-300 ${
                  activeTab === tab.id 
                    ? 'bg-[#0284C7] text-white shadow-md' 
                    : 'text-slate-400 hover:text-white hover:bg-[#0F172A]'
                }`}
              >
                {tab.icon}
                {tab.label}
              </button>
            ))}
          </div>
        </div>

        {/* Packages Grid */}
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 mb-20 justify-center">
          {PRICING[activeTab].map((pkg, i) => (
            <PackageCard key={i} pkg={pkg} />
          ))}
        </div>

        {/* Add-ons Section */}
        <div className="max-w-4xl mx-auto bg-[#050B14] border-2 border-[#1E293B] rounded-xl p-8 md:p-12 shadow-xl">
          <h4 className="text-2xl font-bold font-sans mb-10 text-center flex items-center justify-center gap-4 tracking-tight uppercase">
            <span className="w-16 h-0.5 bg-[#0369A1]"></span>
            Additional Services
            <span className="w-16 h-0.5 bg-[#0369A1]"></span>
          </h4>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-x-12 gap-y-6">
            {ADD_ONS.map((addon, i) => (
              <div key={i} className="flex justify-between items-center py-4 border-b border-[#1E293B]/80">
                <div>
                  <h5 className="text-white font-bold tracking-wide">{addon.name}</h5>
                  <p className="text-slate-400 text-sm font-medium mt-1">{addon.note}</p>
                </div>
                <div className="text-[#38BDF8] font-black text-lg whitespace-nowrap ml-4">
                  {addon.price}
                </div>
              </div>
            ))}
          </div>
        </div>
      </div>
    </section>
  );
};

const TermsAndConditions = () => (
  <section id="terms" className="py-24 bg-[#050B14] text-white border-t border-[#0F172A]">
    <div className="container mx-auto px-6 md:px-12 max-w-4xl">
      <div className="flex items-center gap-5 mb-12">
        <div className="w-14 h-14 rounded bg-[#0F172A] border border-[#1E293B] flex items-center justify-center text-[#38BDF8] shadow-inner">
          <Info size={28} />
        </div>
        <div>
          <h2 className="text-2xl font-bold font-sans tracking-tight">Pelunasan, File Transfer & Edit</h2>
          <p className="text-slate-400 text-sm font-medium mt-1">Harap baca ketentuan berikut sebelum memesan</p>
        </div>
      </div>

      <div className="space-y-4">
        {TERMS.map((term, i) => (
          <div key={i} className="flex gap-4 p-6 rounded bg-[#030712]/50 border border-[#1E293B] hover:border-[#0284C7]/50 transition-colors">
            <div className="text-[#38BDF8] font-black font-sans text-xl w-8 shrink-0">
              {i + 1}.
            </div>
            <p className="text-slate-300 font-medium leading-relaxed text-sm md:text-base">
              {term}
            </p>
          </div>
        ))}
      </div>
    </div>
  </section>
);

const Footer = () => (
  <footer id="contact" className="bg-[#030712] pt-20 pb-10 border-t border-[#0F172A] text-slate-400">
    <div className="container mx-auto px-6 md:px-12">
      <div className="grid grid-cols-1 md:grid-cols-3 gap-12 mb-16">
        <div>
          <h1 className="text-2xl font-bold text-white tracking-widest font-sans mb-6">BALADA <span className="text-[#38BDF8]">CERITA</span></h1>
          <p className="mb-6 leading-relaxed text-sm font-medium">
            Mari berhubung dan bercerita di Balada Cerita. Mengabadikan momen kelulusanmu dengan sentuhan elegan, eksklusif, dan profesional di Banda Aceh.
          </p>
          <div className="flex gap-4">
            <a href="https://instagram.com/baladaceritaa" target="_blank" rel="noreferrer" className="w-10 h-10 rounded bg-[#0F172A] border border-[#1E293B] flex items-center justify-center hover:bg-[#0284C7] hover:border-[#0284C7] hover:text-white transition-all shadow-sm">
              <Instagram size={18} />
            </a>
            <a href="https://wa.me/6285373863898" target="_blank" rel="noreferrer" className="w-10 h-10 rounded bg-[#0F172A] border border-[#1E293B] flex items-center justify-center hover:bg-[#0284C7] hover:border-[#0284C7] hover:text-white transition-all shadow-sm">
              <Phone size={18} />
            </a>
          </div>
        </div>
        
        <div>
          <h4 className="text-white font-bold mb-6 uppercase tracking-widest text-sm">Kontak Kami</h4>
          <ul className="space-y-4 text-sm font-medium">
            <li className="flex items-center gap-3">
              <Phone size={16} className="text-[#38BDF8]" />
              <a href="https://wa.me/6285373863898" target="_blank" rel="noreferrer" className="hover:text-[#38BDF8] transition-colors">+62 853-7386-3898 (WhatsApp)</a>
            </li>
            <li className="flex items-center gap-3">
              <MapPin size={16} className="text-[#38BDF8]" />
              <span>Banda Aceh, Aceh, Indonesia</span>
            </li>
          </ul>
        </div>
        
        <div>
          <h4 className="text-white font-bold mb-6 uppercase tracking-widest text-sm">Teurimong Geunaseh</h4>
          <p className="text-sm leading-relaxed font-medium">
            Terima kasih telah mempercayakan momen berharga Anda kepada kami. Setiap senyuman adalah karya seni bagi kami.
          </p>
        </div>
      </div>
      
      <div className="text-center pt-8 border-t border-[#0F172A] text-xs font-bold tracking-widest text-slate-500 uppercase">
        &copy; {new Date().getFullYear()} BALADA CERITA. ALL RIGHTS RESERVED.
      </div>
    </div>
  </footer>
);

export default function App() {
  return (
    <div className="min-h-screen bg-[#030712] font-sans selection:bg-[#0284C7]/30 selection:text-[#E0F2FE]">
      <Navbar />
      <main>
        <Hero />
        <Portfolio />
        <Pricing />
        <TermsAndConditions />
      </main>
      <Footer />
    </div>
  );
}
