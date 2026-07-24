import React, { useState, useMemo } from "react";
import {
  Search, MapPin, Bell, MessageCircle, ShoppingCart, User, X, ChevronRight,
  ChevronDown, Home as HomeIcon, Store, Building2, Wrench, GraduationCap,
  Landmark, Bus, Truck, Megaphone, Briefcase, Star, CheckCircle2, Plus,
  Minus, ArrowLeft, LayoutDashboard, Package, Users, Receipt, TrendingUp,
  ShieldCheck, Settings, LogOut, Filter, Grid3x3, List as ListIcon, Map as MapIcon,
  Scissors, Car, Droplets, Zap, AlertTriangle, Clock, Calendar, CreditCard,
  Smartphone, Banknote, ChevronLeft, BarChart3, Boxes, Handshake, FileText,
  Eye, EyeOff, Lock, Sparkles, Building, BadgeCheck, Wallet,
  Navigation, Footprints, Satellite, Layers,
  Pencil, Trash2, Inbox, UserCheck, Power
} from "lucide-react";

/* ============================================================
   KENYAN TRADE — interactive prototype
   Parent: Mountlion Marketing Company → Oscarian Express → Kenyan Trade
   Demo-only, local state, no backend.
   ============================================================ */

const BRAND = {
  emerald: "#0B6B4F",
  forest: "#064E3B",
  gold: "#D4A72C",
  goldLight: "#F4E3A1",
  white: "#FFFFFF",
  bg: "#F8FAF9",
  text: "#17221E",
  textSub: "#64748B",
  success: "#16A34A",
  warning: "#F59E0B",
  error: "#DC2626",
  info: "#2563EB",
};

const KES = (n) => "KSh " + n.toLocaleString("en-KE");

/* ---------------- Demo data ---------------- */

const LOCATION = {
  continent: "Africa",
  country: "Kenya",
  region: "Nairobi County",
  city: "Nairobi",
  regionLabel: "County",
};

const LOCATION_TREE = {
  Africa: {
    Kenya: { regionLabel: "County", regions: { "Nairobi County": ["Nairobi", "Kasarani"], "Kiambu County": ["Thika", "Ruiru"], "Mombasa County": ["Mombasa", "Nyali"] } },
    Nigeria: { regionLabel: "State", regions: { Lagos: ["Ikeja", "Lekki"] } },
  },
  "North America": {
    "United States": { regionLabel: "State", regions: { California: ["Los Angeles", "San Francisco"], Texas: ["Austin", "Houston"] } },
    Canada: { regionLabel: "Province", regions: { Ontario: ["Toronto", "Ottawa"] } },
  },
  Europe: {
    "United Kingdom": { regionLabel: "Region/County", regions: { London: ["Camden", "Hackney"] } },
  },
  Asia: {
    India: { regionLabel: "State", regions: { Maharashtra: ["Mumbai", "Pune"] } },
  },
};

const CATEGORIES = [
  { id: "market", label: "Marketplace", icon: Store, view: "marketplace" },
  { id: "houses", label: "Houses", icon: Building2, view: "houses" },
  { id: "super", label: "Supermarket", icon: Boxes, view: "marketplace" },
  { id: "beauty", label: "Beauty & Barber", icon: Scissors, view: "services" },
  { id: "food", label: "Food", icon: Store, view: "marketplace" },
  { id: "transport", label: "Transport", icon: Bus, view: "transport" },
  { id: "jobs", label: "Jobs", icon: Briefcase, view: "education" },
  { id: "education", label: "Education", icon: GraduationCap, view: "education" },
  { id: "helb", label: "HELB & Student", icon: FileText, view: "education" },
  { id: "finance", label: "Banking & Finance", icon: Landmark, view: "finance" },
  { id: "health", label: "Health", icon: Wrench, view: "services" },
  { id: "delivery", label: "Delivery", icon: Truck, view: "delivery" },
  { id: "ads", label: "Advertising", icon: Megaphone, view: "advertising" },
  { id: "bizos", label: "Business Management", icon: LayoutDashboard, view: "business" },
];

const PRODUCTS = [
  { id: "p1", name: "Samsung Galaxy A15 128GB", price: 18500, category: "Phones", seller: "Tech Hub Nairobi", location: "Nairobi CBD", rating: 4.6, verified: true, img: "📱" },
  { id: "p2", name: "Double Door Fridge 220L", price: 42000, category: "Home", seller: "Mama Njeri General Store", location: "Kasarani", rating: 4.4, verified: true, img: "🧊" },
  { id: "p3", name: "Office Desk & Chair Set", price: 15800, category: "Furniture", seller: "Thika Furniture World", location: "Thika", rating: 4.2, verified: false, img: "🪑" },
  { id: "p4", name: "Maize Flour 50kg (Wholesale)", price: 3200, category: "Food", seller: "Kilimo Agrovet", location: "Kiambu", rating: 4.8, verified: true, img: "🌽" },
  { id: "p5", name: "Toyota Axio 2014", price: 950000, category: "Vehicles", seller: "Mombasa Road Motors", location: "Nairobi", rating: 4.5, verified: true, img: "🚗" },
  { id: "p6", name: "Leather Office Shoes", price: 3500, category: "Fashion", seller: "Biashara Fashions", location: "Ngara", rating: 4.1, verified: false, img: "👞" },
];

const HOUSES = [
  { id: "h1", title: "2BR Apartment, Kilimani", price: 45000, period: "month", beds: 2, baths: 2, type: "Apartment", location: "Kilimani, Nairobi", distance: "2.3 km", agent: "Nairobi Homes Ltd", verified: true, img: "🏢" },
  { id: "h2", title: "3BR Bungalow, Ruiru", price: 6500000, period: "sale", beds: 3, baths: 2, type: "House", location: "Ruiru, Kiambu", distance: "18 km", agent: "Kiambu Realty", verified: true, img: "🏡" },
  { id: "h3", title: "Bedsitter, Kasarani", price: 9500, period: "month", beds: 1, baths: 1, type: "Bedsitter", location: "Kasarani, Nairobi", distance: "5.1 km", agent: "Direct Owner", verified: false, img: "🏠" },
  { id: "h4", title: "Commercial Shop, Thika Road", price: 32000, period: "month", beds: 0, baths: 1, type: "Shop", location: "Thika Road", distance: "9 km", agent: "TR Properties", verified: true, img: "🏬" },
];

const SERVICES = [
  { id: "s1", name: "Faiza Beauty Salon & Spa", category: "Salon", location: "Westlands", distance: "1.2 km", rating: 4.7, verified: true, open: true, price: "From KSh 500", icon: Scissors },
  { id: "s2", name: "Njoro Kinyozi", category: "Kinyozi", location: "Kasarani", distance: "3.4 km", rating: 4.5, verified: true, open: true, price: "From KSh 150", icon: Scissors },
  { id: "s3", name: "SwiftFix Mechanics", category: "Mechanic", location: "Industrial Area", distance: "6.7 km", rating: 4.3, verified: true, open: false, price: "From KSh 1,000", icon: Car },
  { id: "s4", name: "AquaFlow Plumbers", category: "Plumber", location: "South B", distance: "4.0 km", rating: 4.6, verified: false, open: true, price: "From KSh 800", icon: Droplets },
  { id: "s5", name: "BrightVolt Electricians", category: "Electrician", location: "Embakasi", distance: "7.2 km", rating: 4.4, verified: true, open: true, price: "From KSh 700", icon: Zap },
];

const STAFF = ["Any available", "Grace M.", "Kevin O.", "Amina W."];
const TIMESLOTS = ["9:00 AM", "10:30 AM", "12:00 PM", "2:00 PM", "3:30 PM", "5:00 PM"];

const BUSINESSES = [
  { id: "b1", name: "Mama Njeri General Store", branch: "Kasarani" },
  { id: "b2", name: "Mama Njeri Salon", branch: "Kasarani" },
  { id: "b3", name: "Nairobi Branch", branch: "CBD" },
  { id: "b4", name: "Mombasa Branch", branch: "Nyali" },
];

const BUSINESS_STATS = {
  b1: { today: 85400, week: 412000, month: 1680000, expenses: 32500, lowStock: 8, pendingSupplier: 75000, pendingDeliveries: 4 },
  b2: { today: 24500, week: 138000, month: 560000, expenses: 12000, lowStock: 2, pendingSupplier: 15000, pendingDeliveries: 1 },
  b3: { today: 61200, week: 298000, month: 1120000, expenses: 41000, lowStock: 5, pendingSupplier: 40000, pendingDeliveries: 2 },
  b4: { today: 33800, week: 176000, month: 690000, expenses: 22000, lowStock: 3, pendingSupplier: 20000, pendingDeliveries: 3 },
};

const INVENTORY = [
  { id: "i1", name: "Maize Flour 2kg", sku: "MF-002", stock: 42, min: 15, buy: 180, sell: 230, supplier: "Kilimo Agrovet" },
  { id: "i2", name: "Cooking Oil 1L", sku: "CO-001", stock: 6, min: 10, buy: 260, sell: 330, supplier: "Golden Oils Ltd" },
  { id: "i3", name: "Sugar 2kg", sku: "SG-002", stock: 18, min: 12, buy: 210, sell: 260, supplier: "Mumias Distributors" },
  { id: "i4", name: "Bread (White)", sku: "BR-100", stock: 5, min: 10, buy: 55, sell: 70, supplier: "Festive Bakers" },
];

const SUPPLIERS = [
  { id: "sp1", name: "Kilimo Agrovet", contact: "0722 xxx xxx", location: "Kiambu", totalPurchased: 420000, totalPaid: 345000, balance: 75000, last: "2026-07-18" },
  { id: "sp2", name: "Golden Oils Ltd", contact: "0733 xxx xxx", location: "Nairobi", totalPurchased: 210000, totalPaid: 210000, balance: 0, last: "2026-07-10" },
  { id: "sp3", name: "Festive Bakers", contact: "0711 xxx xxx", location: "Thika", totalPurchased: 96000, totalPaid: 81000, balance: 15000, last: "2026-07-20" },
];

const EXPENSES_SEED = [
  { id: "e1", category: "Rent", amount: 20000, date: "2026-07-01", by: "Owner", method: "Bank" },
  { id: "e2", category: "Electricity", amount: 4500, date: "2026-07-05", by: "Accountant", method: "M-Pesa" },
  { id: "e3", category: "Transport", amount: 3200, date: "2026-07-14", by: "Manager", method: "Cash" },
];

const AI_INSIGHTS = [
  "Sales increased 18% this month.",
  "Cooking Oil 1L stock may run out soon.",
  "Supplier B offers a lower price on Sugar 2kg.",
  "Highest sales occur from 5 PM to 8 PM.",
  "Expenses increased faster than revenue this week.",
  "Maize Flour 2kg is the best seller.",
];

const PAYMENT_DESTINATIONS = [
  { id: "pd1", type: "M-Pesa Till", masked: "Till •••• 214", primary: true, status: "Active" },
  { id: "pd2", type: "Paybill", masked: "Paybill •••• 908", primary: false, status: "Active" },
  { id: "pd3", type: "Bank Account", masked: "KCB •••• 4471", primary: false, status: "Active" },
  { id: "pd4", type: "Payment Gateway", masked: "Gateway •••• A2", primary: false, status: "Disabled" },
];

const ROLES = [
  "Platform Owner", "Super Admin", "Admin", "Moderator", "Business Owner", "General Manager",
  "Branch Manager", "Accountant", "Salesperson", "Cashier", "Warehouse Manager",
  "Delivery Staff", "Customer Support", "Customer",
];

const MY_PROPERTIES_SEED = [
  { id: "mp1", title: "2BR Apartment, Kilimani", price: 45000, period: "month", beds: 2, baths: 2, type: "Apartment", location: "Kilimani, Nairobi", description: "Bright 2 bedroom apartment with parking, backup water and 24hr security.", status: "Active", verification: "Verified", inquiries: 5, img: "🏢" },
  { id: "mp2", title: "Bedsitter, Kasarani", price: 9500, period: "month", beds: 1, baths: 1, type: "Bedsitter", location: "Kasarani, Nairobi", description: "Cozy bedsitter close to Kasarani stage, tarmac access.", status: "Active", verification: "Pending review", inquiries: 2, img: "🏠" },
  { id: "mp3", title: "Land Parcel, Ruiru (1/8 acre)", price: 1800000, period: "sale", beds: 0, baths: 0, type: "Land", location: "Ruiru, Kiambu", description: "Ready title deed, near tarmac, ideal for residential development.", status: "Draft", verification: "Not submitted", inquiries: 0, img: "📐" },
];

const MY_PRODUCTS_SEED = [
  { id: "mpr1", name: "Samsung Galaxy A15 128GB", price: 18500, stock: 12, category: "Phones", status: "Active", img: "📱" },
  { id: "mpr2", name: "Double Door Fridge 220L", price: 42000, stock: 3, category: "Home", status: "Active", img: "🧊" },
];

const MY_SERVICES_SEED = [
  { id: "ms1", name: "Faiza Beauty Salon & Spa", category: "Salon", price: "From KSh 500", hours: "9:00 AM – 7:00 PM", open: true, status: "Active", inquiries: 8 },
];

const MAP_ORIGIN = { x: 50, y: 88, label: "You" };

const MAP_DESTINATIONS = [
  { id: "d1", name: "Tech Hub Nairobi", type: "Electronics shop", x: 28, y: 38, distance: "2.1 km", drive: "8 min", walk: "26 min", transit: "15 min" },
  { id: "d2", name: "Faiza Beauty Salon", type: "Salon", x: 62, y: 55, distance: "3.4 km", drive: "12 min", walk: "41 min", transit: "20 min" },
  { id: "d3", name: "Kilimani Apartments", type: "Houses", x: 78, y: 28, distance: "5.0 km", drive: "17 min", walk: "58 min", transit: "25 min" },
  { id: "d4", name: "KCB Bank Kasarani", type: "Bank", x: 38, y: 66, distance: "1.6 km", drive: "6 min", walk: "20 min", transit: "10 min" },
];

/* ---------------- Small UI helpers ---------------- */

function Badge({ children, tone = "emerald" }) {
  const tones = {
    emerald: { bg: "#E7F3EE", color: BRAND.emerald },
    gold: { bg: "#FBF3DC", color: "#8A6B10" },
    error: { bg: "#FCE8E6", color: BRAND.error },
    info: { bg: "#E8EFFC", color: BRAND.info },
    slate: { bg: "#F1F5F9", color: BRAND.textSub },
  };
  const t = tones[tone];
  return (
    <span
      className="inline-flex items-center gap-1 rounded-full px-2 py-0.5 text-[11px] font-semibold"
      style={{ background: t.bg, color: t.color }}
    >
      {children}
    </span>
  );
}

function Verified({ small }) {
  return (
    <span className="inline-flex items-center gap-1 text-[11px] font-semibold" style={{ color: BRAND.emerald }}>
      <BadgeCheck size={small ? 12 : 14} /> Verified
    </span>
  );
}

function PrimaryButton({ children, onClick, className = "", full, icon: Icon }) {
  return (
    <button
      onClick={onClick}
      className={`inline-flex items-center justify-center gap-2 rounded-xl px-5 py-3 text-sm font-semibold text-white transition active:scale-[0.98] hover:brightness-110 ${full ? "w-full" : ""} ${className}`}
      style={{ background: BRAND.emerald }}
    >
      {Icon && <Icon size={16} />}
      {children}
    </button>
  );
}

function GhostButton({ children, onClick, className = "", full, icon: Icon }) {
  return (
    <button
      onClick={onClick}
      className={`inline-flex items-center justify-center gap-2 rounded-xl border px-5 py-3 text-sm font-semibold transition active:scale-[0.98] ${full ? "w-full" : ""} ${className}`}
      style={{ borderColor: "#D8E3DE", color: BRAND.text }}
    >
      {Icon && <Icon size={16} />}
      {children}
    </button>
  );
}

function GoldButton({ children, onClick, className = "", icon: Icon }) {
  return (
    <button
      onClick={onClick}
      className={`inline-flex items-center justify-center gap-2 rounded-xl px-5 py-3 text-sm font-bold transition active:scale-[0.98] hover:brightness-105 ${className}`}
      style={{ background: BRAND.gold, color: BRAND.forest }}
    >
      {Icon && <Icon size={16} />}
      {children}
    </button>
  );
}

function Modal({ open, onClose, title, children, wide }) {
  if (!open) return null;
  return (
    <div className="fixed inset-0 z-50 flex items-end sm:items-center justify-center bg-black/40 backdrop-blur-sm" onClick={onClose}>
      <div
        className={`w-full ${wide ? "sm:max-w-2xl" : "sm:max-w-md"} max-h-[88vh] overflow-y-auto rounded-t-3xl sm:rounded-3xl bg-white p-5 shadow-2xl`}
        onClick={(e) => e.stopPropagation()}
      >
        <div className="mb-4 flex items-center justify-between">
          <h3 className="text-lg font-bold" style={{ color: BRAND.text, fontFamily: "Fraunces, serif" }}>{title}</h3>
          <button onClick={onClose} className="rounded-full p-1.5 hover:bg-slate-100">
            <X size={18} />
          </button>
        </div>
        {children}
      </div>
    </div>
  );
}

function SectionHeader({ eyebrow, title, action }) {
  return (
    <div className="mb-4 flex items-end justify-between">
      <div>
        {eyebrow && <div className="mb-1 text-[11px] font-bold uppercase tracking-wider" style={{ color: BRAND.gold }}>{eyebrow}</div>}
        <h2 className="text-xl font-bold" style={{ color: BRAND.text, fontFamily: "Fraunces, serif" }}>{title}</h2>
      </div>
      {action}
    </div>
  );
}

function StatCard({ label, value, tone = "emerald", icon: Icon }) {
  const toneColor = { emerald: BRAND.emerald, error: BRAND.error, gold: "#8A6B10", info: BRAND.info }[tone];
  return (
    <div className="rounded-2xl border bg-white p-4" style={{ borderColor: "#E7EEEA" }}>
      <div className="mb-2 flex items-center justify-between">
        <span className="text-xs font-semibold" style={{ color: BRAND.textSub }}>{label}</span>
        {Icon && <Icon size={16} color={toneColor} />}
      </div>
      <div className="text-lg font-bold" style={{ color: toneColor, fontFamily: "Fraunces, serif" }}>{value}</div>
    </div>
  );
}

/* ============================================================
   APP
   ============================================================ */

export default function KenyanTradeApp() {
  const [view, setView] = useState("home");
  const [prevView, setPrevView] = useState("home");
  const [toast, setToast] = useState(null);

  const goto = (v) => {
    setPrevView(view);
    setView(v);
    window?.scrollTo?.({ top: 0, behavior: "smooth" });
  };

  const notify = (msg) => {
    setToast(msg);
    setTimeout(() => setToast(null), 2200);
  };

  // Location
  const [location, setLocation] = useState(LOCATION);
  const [locationOpen, setLocationOpen] = useState(false);

  // Search
  const [searchOpen, setSearchOpen] = useState(false);
  const [query, setQuery] = useState("");

  // Cart
  const [cart, setCart] = useState([]);
  const [cartOpen, setCartOpen] = useState(false);
  const [checkoutStep, setCheckoutStep] = useState(0); // 0 none,1 review,2 payment,3 confirmed
  const cartTotal = cart.reduce((s, i) => s + i.price * i.qty, 0);

  const addToCart = (product) => {
    setCart((c) => {
      const found = c.find((i) => i.id === product.id);
      if (found) return c.map((i) => (i.id === product.id ? { ...i, qty: i.qty + 1 } : i));
      return [...c, { ...product, qty: 1 }];
    });
    notify(`${product.name} added to cart`);
  };
  const changeQty = (id, delta) => {
    setCart((c) => c.map((i) => (i.id === id ? { ...i, qty: Math.max(1, i.qty + delta) } : i)).filter((i) => i.qty > 0));
  };

  // Product detail
  const [activeProduct, setActiveProduct] = useState(null);

  // Houses
  const [activeHouse, setActiveHouse] = useState(null);

  // Services + booking
  const [activeService, setActiveService] = useState(null);
  const [booking, setBooking] = useState(null); // {service, staff, date, time, step}

  // Notifications / messages / profile
  const [notifOpen, setNotifOpen] = useState(false);
  const [msgOpen, setMsgOpen] = useState(false);
  const [profileOpen, setProfileOpen] = useState(false);

  // Business OS state
  const [activeBusiness, setActiveBusiness] = useState("b1");
  const [bizTab, setBizTab] = useState("dashboard");
  const [inventory, setInventory] = useState(INVENTORY);
  const [suppliers, setSuppliers] = useState(SUPPLIERS);
  const [expenses, setExpenses] = useState(EXPENSES_SEED);
  const [sales, setSales] = useState([]);
  const [newSaleOpen, setNewSaleOpen] = useState(false);
  const [addProductOpen, setAddProductOpen] = useState(false);
  const [addSupplierOpen, setAddSupplierOpen] = useState(false);
  const [addExpenseOpen, setAddExpenseOpen] = useState(false);
  const stats = BUSINESS_STATS[activeBusiness];

  // Owner center
  const [ownerAuthed, setOwnerAuthed] = useState(false);
  const [ownerTab, setOwnerTab] = useState("overview");
  const [destinations, setDestinations] = useState(PAYMENT_DESTINATIONS);

  // Manage listings (agents / landlords / sellers / service providers)
  const [manageTab, setManageTab] = useState("properties");
  const [myProperties, setMyProperties] = useState(MY_PROPERTIES_SEED);
  const [myProducts, setMyProducts] = useState(MY_PRODUCTS_SEED);
  const [myServices, setMyServices] = useState(MY_SERVICES_SEED);
  const [propertyForm, setPropertyForm] = useState(null); // null | 'new' | listing object
  const [productForm, setProductForm] = useState(null);
  const [serviceForm, setServiceForm] = useState(null);
  const [inquiriesFor, setInquiriesFor] = useState(null);
  const [identityVerification, setIdentityVerification] = useState("unverified"); // unverified | pending | verified
  const [verifyModalOpen, setVerifyModalOpen] = useState(false);

  const filteredProducts = useMemo(() => {
    if (!query) return PRODUCTS;
    return PRODUCTS.filter((p) => p.name.toLowerCase().includes(query.toLowerCase()) || p.category.toLowerCase().includes(query.toLowerCase()));
  }, [query]);

  /* ---------------- Header ---------------- */

  function Header() {
    return (
      <header className="sticky top-0 z-40 border-b bg-white/95 backdrop-blur" style={{ borderColor: "#EAF0EC" }}>
        <div className="mx-auto flex max-w-6xl items-center gap-3 
