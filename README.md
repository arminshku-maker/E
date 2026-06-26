import { useState, useMemo } from "react";
import {
  Building2, Users, UserCheck, Star, LogOut, Plus, Phone, MessageSquare,
  Search, TrendingUp, FileText, DollarSign, ChevronDown, X, Edit2,
  Trash2, Award, Crown, Medal, Eye, EyeOff, Home, BarChart2, User
} from "lucide-react";

type Role = "manager" | "consultant";
type FollowUpStatus = "waiting" | "called" | "negotiating" | "closed" | "rejected";

interface UserAccount {
  id: string;
  name: string;
  username: string;
  password: string;
  role: Role;
  initials: string;
}

interface Client {
  id: string;
  consultantId: string;
  name: string;
  phone: string;
  comment: string;
  followUpStatus: FollowUpStatus;
  createdAt: string;
  contractAmount: number;
  paymentAmount: number;
}

const USERS: UserAccount[] = [
  { id: "1", name: "احمد رضایی", username: "manager", password: "admin123", role: "manager", initials: "ا ر" },
  { id: "2", name: "مریم احمدی", username: "maryam", password: "pass123", role: "consultant", initials: "م ا" },
  { id: "3", name: "علی محمدی", username: "ali", password: "pass123", role: "consultant", initials: "ع م" },
  { id: "4", name: "سارا کریمی", username: "sara", password: "pass123", role: "consultant", initials: "س ک" },
  { id: "5", name: "رضا حسینی", username: "reza", password: "pass123", role: "consultant", initials: "ر ح" },
];

const STATUS_LABELS: Record<FollowUpStatus, string> = {
  waiting: "در انتظار تماس",
  called: "تماس گرفته شده",
  negotiating: "در حال مذاکره",
  closed: "قرارداد بسته شد",
  rejected: "عدم تمایل",
};

const STATUS_CLASSES: Record<FollowUpStatus, string> = {
  waiting: "bg-amber-50 text-amber-700 border border-amber-200",
  called: "bg-blue-50 text-blue-700 border border-blue-200",
  negotiating: "bg-purple-50 text-purple-700 border border-purple-200",
  closed: "bg-emerald-50 text-emerald-700 border border-emerald-200",
  rejected: "bg-red-50 text-red-700 border border-red-200",
};

const INITIAL_CLIENTS: Client[] = [
  { id: "c1", consultantId: "2", name: "حسین نجفی", phone: "09123456789", comment: "به دنبال آپارتمان ۱۲۰ متری در تهران، محدوده نیاوران", followUpStatus: "negotiating", createdAt: "۱۴۰۳/۰۳/۱۵", contractAmount: 0, paymentAmount: 0 },
  { id: "c2", consultantId: "2", name: "فاطمه صادقی", phone: "09351234567", comment: "بودجه ۵ میلیارد، منطقه ۱ و ۲، تحویل فوری", followUpStatus: "closed", createdAt: "۱۴۰۳/۰۳/۱۰", contractAmount: 4800000000, paymentAmount: 500000000 },
  { id: "c3", consultantId: "2", name: "بهرام کشاورز", phone: "09219876543", comment: "دفتر اداری ۱۰۰ متری در ونک", followUpStatus: "called", createdAt: "۱۴۰۳/۰۳/۲۲", contractAmount: 0, paymentAmount: 0 },
  { id: "c4", consultantId: "3", name: "محمد قاسمی", phone: "09214567890", comment: "ویلا در شمال، بودجه باز، تابستان امسال", followUpStatus: "called", createdAt: "۱۴۰۳/۰۳/۱۸", contractAmount: 0, paymentAmount: 0 },
  { id: "c5", consultantId: "3", name: "زهرا موسوی", phone: "09167890123", comment: "دفتر تجاری ۱۵۰ متری در شهرک غرب", followUpStatus: "closed", createdAt: "۱۴۰۳/۰۲/۲۸", contractAmount: 7200000000, paymentAmount: 720000000 },
  { id: "c6", consultantId: "3", name: "امیر تهرانی", phone: "09305551234", comment: "سرمایه‌گذاری در پروژه مسکونی", followUpStatus: "rejected", createdAt: "۱۴۰۳/۰۳/۰۲", contractAmount: 0, paymentAmount: 0 },
  { id: "c7", consultantId: "4", name: "کاظم رحیمی", phone: "09109876543", comment: "آپارتمان ۸۰ متری، اجاره یا خرید، منطقه ۵", followUpStatus: "waiting", createdAt: "۱۴۰۳/۰۳/۲۰", contractAmount: 0, paymentAmount: 0 },
  { id: "c8", consultantId: "4", name: "شیرین ملکی", phone: "09378901234", comment: "خانه ویلایی ۳۰۰ متری با حیاط", followUpStatus: "negotiating", createdAt: "۱۴۰۳/۰۳/۱۴", contractAmount: 0, paymentAmount: 0 },
  { id: "c9", consultantId: "5", name: "نرگس جعفری", phone: "09385678901", comment: "زمین تجاری ۵۰۰ متری در اتوبان", followUpStatus: "negotiating", createdAt: "۱۴۰۳/۰۳/۱۲", contractAmount: 0, paymentAmount: 0 },
  { id: "c10", consultantId: "5", name: "سعید ابراهیمی", phone: "09012345678", comment: "مجتمع مسکونی ۲۰ واحدی، سرمایه‌گذاری کلان", followUpStatus: "closed", createdAt: "۱۴۰۳/۰۳/۰۵", contractAmount: 12500000000, paymentAmount: 1250000000 },
  { id: "c11", consultantId: "5", name: "پریسا حیدری", phone: "09154321098", comment: "آپارتمان لوکس ۲۰۰ متری، پنت‌هاوس", followUpStatus: "closed", createdAt: "۱۴۰۳/۰۲/۱۵", contractAmount: 9800000000, paymentAmount: 980000000 },
];

function formatAmount(amount: number): string {
  if (amount >= 1000000000) return `${(amount / 1000000000).toFixed(1)} میلیارد`;
  if (amount >= 1000000) return `${(amount / 1000000).toFixed(0)} میلیون`;
  return amount.toLocaleString("fa-IR");
}

export default function App() {
  const [currentUser, setCurrentUser] = useState<UserAccount | null>(null);
  const [clients, setClients] = useState<Client[]>(INITIAL_CLIENTS);
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");
  const [loginError, setLoginError] = useState("");
  const [showPassword, setShowPassword] = useState(false);

  const [showAddClient, setShowAddClient] = useState(false);
  const [editingClient, setEditingClient] = useState<Client | null>(null);
  const [search, setSearch] = useState("");
  const [managerTab, setManagerTab] = useState<"consultants" | "clients" | "ranking">("consultants");
  const [selectedConsultantId, setSelectedConsultantId] = useState<string | null>(null);
  const [statusFilter, setStatusFilter] = useState<FollowUpStatus | "all">("all");

  const [newClient, setNewClient] = useState({
    name: "", phone: "", comment: "", followUpStatus: "waiting" as FollowUpStatus,
    contractAmount: 0, paymentAmount: 0,
  });

  const handleLogin = () => {
    const user = USERS.find(u => u.username === username && u.password === password);
    if (user) { setCurrentUser(user); setLoginError(""); }
    else setLoginError("نام کاربری یا رمز عبور اشتباه است");
  };

  const handleAddClient = () => {
    if (!newClient.name.trim() || !newClient.phone.trim()) return;
    setClients(prev => [...prev, {
      id: `c${Date.now()}`, consultantId: currentUser!.id,
      name: newClient.name, phone: newClient.phone, comment: newClient.comment,
      followUpStatus: newClient.followUpStatus,
      createdAt: new Date().toLocaleDateString("fa-IR"),
      contractAmount: newClient.contractAmount, paymentAmount: newClient.paymentAmount,
    }]);
    setNewClient({ name: "", phone: "", comment: "", followUpStatus: "waiting", contractAmount: 0, paymentAmount: 0 });
    setShowAddClient(false);
  };

  const handleSaveEdit = () => {
    if (!editingClient) return;
    setClients(prev => prev.map(c => c.id === editingClient.id ? editingClient : c));
    setEditingClient(null);
  };

  const handleDelete = (id: string) => {
    setClients(prev => prev.filter(c => c.id !== id));
  };

  const consultantRanking = useMemo(() => {
    return USERS.filter(u => u.role === "consultant").map(c => {
      const cc = clients.filter(cl => cl.consultantId === c.id);
      return {
        ...c,
        clientCount: cc.length,
        closedCount: cc.filter(cl => cl.followUpStatus === "closed").length,
        totalPayment: cc.reduce((s, cl) => s + cl.paymentAmount, 0),
        totalContract: cc.reduce((s, cl) => s + cl.contractAmount, 0),
      };
    }).sort((a, b) => b.closedCount - a.closedCount || b.totalPayment - a.totalPayment);
  }, [clients]);

  if (!currentUser) {
    return (
      <div dir="rtl" className="min-h-screen flex" style={{ fontFamily: "Vazirmatn, sans-serif" }}>
        <div className="hidden lg:flex lg:w-1/2 relative overflow-hidden">
          <img
            src="https://images.unsplash.com/photo-1486325212027-8081e485255e?w=900&h=1200&fit=crop&auto=format"
            alt="ساختمان مدرن"
            className="absolute inset-0 w-full h-full object-cover"
          />
          <div className="absolute inset-0 bg-gradient-to-br from-[#1a2744]/90 via-[#1a2744]/70 to-[#1a2744]/40" />
          <div className="relative z-10 flex flex-col justify-between p-12 text-white">
            <div className="flex items-center gap-3">
              <div className="w-10 h-10 bg-[#c9a227] rounded-lg flex items-center justify-center">
                <Building2 className="w-6 h-6 text-white" />
              </div>
              <span className="text-xl font-bold tracking-wide">املاک ایوان</span>
            </div>
            <div>
              <h1 className="text-4xl font-bold leading-relaxed mb-4">مدیریت هوشمند<br />مشاوران املاک</h1>
              <p className="text-white/70 text-lg leading-relaxed">
                پیگیری مشتریان، ثبت قراردادها و رتبه‌بندی مشاوران
                در یک پلتفرم یکپارچه
              </p>
              <div className="mt-8 grid grid-cols-3 gap-6">
                {[
                  { label: "مشاور فعال", value: "۴" },
                  { label: "مشتری ثبت‌شده", value: "۱۱" },
                  { label: "قرارداد بسته", value: "۴" },
                ].map(item => (
                  <div key={item.label} className="border border-white/20 rounded-xl p-4 backdrop-blur-sm bg-white/5">
                    <div className="text-2xl font-bold text-[#c9a227]">{item.value}</div>
                    <div className="text-sm text-white/60 mt-1">{item.label}</div>
                  </div>
                ))}
              </div>
            </div>
          </div>
        </div>

        <div className="flex-1 flex items-center justify-center bg-[#f5f6fa] p-6">
          <div className="w-full max-w-md">
            <div className="flex items-center gap-3 mb-8 lg:hidden">
              <div className="w-10 h-10 bg-[#1a2744] rounded-lg flex items-center justify-center">
                <Building2 className="w-6 h-6 text-white" />
              </div>
              <span className="text-xl font-bold text-[#1a2744]">املاک ایوان</span>
            </div>

            <div className="bg-white rounded-2xl p-8 shadow-sm border border-[#1a2744]/10">
              <h2 className="text-2xl font-bold text-[#1a2744] mb-1">ورود به سیستم</h2>
              <p className="text-gray-400 text-sm mb-8">اطلاعات حساب کاربری خود را وارد کنید</p>

              <div className="space-y-4">
                <div>
                  <label className="block text-sm font-medium text-[#1a2744] mb-2">نام کاربری</label>
                  <input
                    type="text"
                    value={username}
                    onChange={e => setUsername(e.target.value)}
                    onKeyDown={e => e.key === "Enter" && handleLogin()}
                    placeholder="نام کاربری خود را وارد کنید"
                    className="w-full px-4 py-3 rounded-xl bg-[#f0f2f8] border border-transparent focus:border-[#1a2744] focus:outline-none text-[#1a2744] placeholder-gray-400 transition-colors"
                  />
                </div>
                <div>
                  <label className="block text-sm font-medium text-[#1a2744] mb-2">رمز عبور</label>
                  <div className="relative">
                    <input
                      type={showPassword ? "text" : "password"}
                      value={password}
                      onChange={e => setPassword(e.target.value)}
                      onKeyDown={e => e.key === "Enter" && handleLogin()}
                      placeholder="رمز عبور خود را وارد کنید"
                      className="w-full px-4 py-3 rounded-xl bg-[#f0f2f8] border border-transparent focus:border-[#1a2744] focus:outline-none text-[#1a2744] placeholder-gray-400 transition-colors pl-12"
                    />
                    <button
                      onClick={() => setShowPassword(!showPassword)}
                      className="absolute left-3 top-1/2 -translate-y-1/2 text-gray-400 hover:text-[#1a2744] transition-colors"
                    >
                      {showPassword ? <EyeOff className="w-5 h-5" /> : <Eye className="w-5 h-5" />}
                    </button>
                  </div>
                </div>

                {loginError && (
                  <div className="bg-red-50 border border-red-200 text-red-600 px-4 py-3 rounded-xl text-sm">
                    {loginError}
                  </div>
                )}

                <button
                  onClick={handleLogin}
                  className="w-full bg-[#1a2744] hover:bg-[#243560] text-white font-semibold py-3 rounded-xl transition-colors"
                >
                  ورود به سیستم
                </button>
              </div>

              <div className="mt-8 pt-6 border-t border-gray-100">
                <p className="text-xs text-gray-400 mb-3 text-center">حساب‌های آزمایشی:</p>
                <div className="space-y-2">
                  {[
                    { label: "مدیر", user: "manager", pass: "admin123", color: "bg-[#1a2744]" },
                    { label: "مشاور", user: "maryam", pass: "pass123", color: "bg-[#c9a227]" },
                  ].map(acc => (
                    <button
                      key={acc.user}
                      onClick={() => { setUsername(acc.user); setPassword(acc.pass); }}
                      className="w-full flex items-center gap-3 px-4 py-2.5 rounded-xl border border-gray-100 hover:bg-gray-50 transition-colors text-right"
                    >
                      <span className={`${acc.color} text-white text-xs px-2 py-1 rounded-md font-medium`}>{acc.label}</span>
                      <span className="text-sm text-gray-500">{acc.user} / {acc.pass}</span>
                    </button>
                  ))}
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    );
  }

  if (currentUser.role === "manager") {
    const allConsultants = USERS.filter(u => u.role === "consultant");
    const selectedConsultant = selectedConsultantId ? USERS.find(u => u.id === selectedConsultantId) : null;
    const displayClients = selectedConsultantId
      ? clients.filter(c => c.consultantId === selectedConsultantId)
      : clients;
    const filteredManagerClients = displayClients.filter(c =>
      c.name.includes(search) || c.phone.includes(search)
    );

    return (
      <div dir="rtl" className="min-h-screen bg-[#f5f6fa]" style={{ fontFamily: "Vazirmatn, sans-serif" }}>
        <header className="bg-[#1a2744] text-white sticky top-0 z-40">
          <div className="max-w-5xl mx-auto px-4 py-4 flex items-center justify-between">
            <div className="flex items-center gap-3">
              <div className="w-9 h-9 bg-[#c9a227] rounded-lg flex items-center justify-center">
                <Building2 className="w-5 h-5 text-white" />
              </div>
              <div>
                <div className="font-bold text-base leading-none">املاک ایوان</div>
                <div className="text-xs text-white/50 mt-0.5">پنل مدیریت</div>
              </div>
            </div>
            <div className="flex items-center gap-3">
              <div className="hidden sm:flex items-center gap-2">
                <div className="w-8 h-8 bg-white/10 rounded-full flex items-center justify-center text-xs font-bold">
                  {currentUser.initials}
                </div>
                <span className="text-sm text-white/80">{currentUser.name}</span>
              </div>
              <button
                onClick={() => setCurrentUser(null)}
                className="flex items-center gap-1.5 text-white/60 hover:text-white transition-colors text-sm"
              >
                <LogOut className="w-4 h-4" />
                <span className="hidden sm:inline">خروج</span>
              </button>
            </div>
          </div>
        </header>

        <div className="max-w-5xl mx-auto px-4 py-6">
          <div className="grid grid-cols-2 sm:grid-cols-4 gap-4 mb-6">
            {[
              { label: "مشاوران فعال", value: allConsultants.length, icon: Users, color: "text-[#1a2744]", bg: "bg-[#1a2744]/10" },
              { label: "کل مشتریان", value: clients.length, icon: UserCheck, color: "text-[#c9a227]", bg: "bg-[#c9a227]/10" },
              { label: "قراردادهای بسته", value: clients.filter(c => c.followUpStatus === "closed").length, icon: FileText, color: "text-emerald-600", bg: "bg-emerald-50" },
              { label: "کل واریزی", value: formatAmount(clients.reduce((s, c) => s + c.paymentAmount, 0)), icon: DollarSign, color: "text-purple-600", bg: "bg-purple-50" },
            ].map(stat => (
              <div key={stat.label} className="bg-white rounded-2xl p-4 border border-[#1a2744]/8 shadow-sm">
                <div className={`w-10 h-10 ${stat.bg} rounded-xl flex items-center justify-center mb-3`}>
                  <stat.icon className={`w-5 h-5 ${stat.color}`} />
                </div>
                <div className="text-xl font-bold text-[#1a2744]">{stat.value}</div>
                <div className="text-xs text-gray-400 mt-0.5">{stat.label}</div>
              </div>
            ))}
          </div>

          <div className="bg-white rounded-2xl border border-[#1a2744]/8 shadow-sm overflow-hidden">
            <div className="flex border-b border-gray-100">
              {([
                { key: "consultants", label: "مشاورها", icon: Users },
                { key: "clients", label: "مشتریان", icon: UserCheck },
                { key: "ranking", label: "رنکینگ", icon: Award },
              ] as const).map(tab => (
                <button
                  key={tab.key}
                  onClick={() => { setManagerTab(tab.key); setSelectedConsultantId(null); setSearch(""); }}
                  className={`flex-1 flex items-center justify-center gap-2 py-3.5 text-sm font-medium transition-colors border-b-2 ${
                    managerTab === tab.key
                      ? "border-[#1a2744] text-[#1a2744] bg-[#f5f6fa]"
                      : "border-transparent text-gray-400 hover:text-gray-600"
                  }`}
                >
                  <tab.icon className="w-4 h-4" />
                  <span className="hidden sm:inline">{tab.label}</span>
                </button>
              ))}
            </div>

            <div className="p-5">
              {managerTab === "consultants" && (
                <div className="space-y-3">
                  {allConsultants.map(consultant => {
                    const cc = clients.filter(c => c.consultantId === consultant.id);
                    const closed = cc.filter(c => c.followUpStatus === "closed").length;
                    const payment = cc.reduce((s, c) => s + c.paymentAmount, 0);
                    return (
                      <div key={consultant.id} className="flex items-center justify-between p-4 rounded-xl border border-gray-100 hover:border-[#1a2744]/20 hover:bg-[#f5f6fa] transition-all group">
                        <div className="flex items-center gap-3">
                          <div className="w-10 h-10 bg-[#1a2744] rounded-full flex items-center justify-center text-white text-xs font-bold">
                            {consultant.initials}
                          </div>
                          <div>
                            <div className="font-semibold text-[#1a2744] text-sm">{consultant.name}</div>
                            <div className="text-xs text-gray-400 mt-0.5">@{consultant.username}</div>
                          </div>
                        </div>
                        <div className="flex items-center gap-4 sm:gap-6">
                          <div className="text-center hidden sm:block">
                            <div className="text-sm font-bold text-[#1a2744]">{cc.length}</div>
                            <div className="text-xs text-gray-400">مشتری</div>
                          </div>
                          <div className="text-center hidden sm:block">
                            <div className="text-sm font-bold text-emerald-600">{closed}</div>
                            <div className="text-xs text-gray-400">قرارداد</div>
                          </div>
                          <div className="text-center hidden sm:block">
                            <div className="text-sm font-bold text-[#c9a227]">{formatAmount(payment)}</div>
                            <div className="text-xs text-gray-400">واریزی</div>
                          </div>
                          <button
                            onClick={() => { setSelectedConsultantId(consultant.id); setManagerTab("clients"); }}
                            className="text-xs bg-[#1a2744] text-white px-3 py-1.5 rounded-lg hover:bg-[#243560] transition-colors opacity-0 group-hover:opacity-100"
                          >
                            مشاهده مشتریان
                          </button>
                        </div>
                      </div>
                    );
                  })}
                </div>
              )}

              {managerTab === "clients" && (
                <div>
                  <div className="flex flex-col sm:flex-row gap-3 mb-4">
                    <div className="relative flex-1">
                      <Search className="absolute right-3 top-1/2 -translate-y-1/2 w-4 h-4 text-gray-400" />
                      <input
                        type="text"
                        value={search}
                        onChange={e => setSearch(e.target.value)}
                        placeholder="جستجو در مشتریان..."
                        className="w-full pr-10 pl-4 py-2.5 rounded-xl bg-[#f0f2f8] border border-transparent focus:border-[#1a2744] focus:outline-none text-sm"
                      />
                    </div>
                    {selectedConsultantId && (
                      <button
                        onClick={() => setSelectedConsultantId(null)}
                        className="flex items-center gap-2 text-sm text-[#1a2744] bg-[#1a2744]/10 px-4 py-2.5 rounded-xl hover:bg-[#1a2744]/20 transition-colors"
                      >
                        <X className="w-3.5 h-3.5" />
                        {selectedConsultant?.name}
                      </button>
                    )}
                  </div>
                  <div className="space-y-3">
                    {filteredManagerClients.map(client => {
                      const consultant = USERS.find(u => u.id === client.consultantId);
                      return (
                        <div key={client.id} className="p-4 rounded-xl border border-gray-100 hover:border-[#1a2744]/20 transition-colors">
                          <div className="flex items-start justify-between gap-3">
                            <div className="flex items-center gap-3 flex-1 min-w-0">
                              <div className="w-9 h-9 bg-[#f0f2f8] rounded-full flex items-center justify-center flex-shrink-0">
                                <User className="w-4 h-4 text-[#1a2744]" />
                              </div>
                              <div className="min-w-0">
                                <div className="font-semibold text-[#1a2744] text-sm">{client.name}</div>
                                <div className="text-xs text-gray-400 mt-0.5 flex items-center gap-1">
                                  <Phone className="w-3 h-3" />
                                  {client.phone}
                                </div>
                              </div>
                            </div>
                            <div className="flex flex-col items-end gap-2 flex-shrink-0">
                              <span className={`text-xs px-2.5 py-1 rounded-full font-medium ${STATUS_CLASSES[client.followUpStatus]}`}>
                                {STATUS_LABELS[client.followUpStatus]}
                              </span>
                              {consultant && (
                                <span className="text-xs text-gray-400 bg-gray-50 px-2 py-0.5 rounded-md">{consultant.name}</span>
                              )}
                            </div>
                          </div>
                          {client.comment && (
                            <p className="text-xs text-gray-500 mt-3 bg-gray-50 rounded-lg px-3 py-2 leading-relaxed">{client.comment}</p>
                          )}
                          {client.contractAmount > 0 && (
                            <div className="flex gap-4 mt-3 pt-3 border-t border-gray-100">
                              <div className="text-xs text-gray-500">قرارداد: <span className="font-semibold text-[#1a2744]">{formatAmount(client.contractAmount)}</span></div>
                              <div className="text-xs text-gray-500">واریز: <span className="font-semibold text-[#c9a227]">{formatAmount(client.paymentAmount)}</span></div>
                            </div>
                          )}
                        </div>
                      );
                    })}
                    {filteredManagerClients.length === 0 && (
                      <div className="text-center py-12 text-gray-400 text-sm">مشتری‌ای یافت نشد</div>
                    )}
                  </div>
                </div>
              )}

              {managerTab === "ranking" && (
                <div>
                  <h3 className="font-bold text-[#1a2744] mb-4">رتبه‌بندی مشاوران</h3>
                  <div className="space-y-3">
                    {consultantRanking.map((c, idx) => (
                      <div key={c.id} className={`p-4 rounded-xl border transition-colors ${idx === 0 ? "border-[#c9a227]/40 bg-[#c9a227]/5" : "border-gray-100"}`}>
                        <div className="flex items-center gap-4">
                          <div className={`w-10 h-10 rounded-xl flex items-center justify-center font-bold text-lg ${
                            idx === 0 ? "bg-[#c9a227] text-white" :
                            idx === 1 ? "bg-gray-300 text-gray-700" :
                            idx === 2 ? "bg-amber-700/20 text-amber-800" :
                            "bg-gray-100 text-gray-500"
                          }`}>
                            {idx === 0 ? <Crown className="w-5 h-5" /> : idx + 1}
                          </div>
                          <div className="w-9 h-9 bg-[#1a2744] rounded-full flex items-center justify-center text-white text-xs font-bold">
                            {c.initials}
                          </div>
                          <div className="flex-1">
                            <div className="font-semibold text-[#1a2744] text-sm">{c.name}</div>
                            <div className="text-xs text-gray-400 mt-0.5">{c.clientCount} مشتری ثبت‌شده</div>
                          </div>
                          <div className="grid grid-cols-2 gap-4 text-center">
                            <div>
                              <div className="text-base font-bold text-emerald-600">{c.closedCount}</div>
                              <div className="text-xs text-gray-400">قرارداد</div>
                            </div>
                            <div>
                              <div className="text-sm font-bold text-[#c9a227]">{formatAmount(c.totalPayment)}</div>
                              <div className="text-xs text-gray-400">واریزی</div>
                            </div>
                          </div>
                        </div>
                        {idx === 0 && (
                          <div className="mt-3 pt-3 border-t border-[#c9a227]/20">
                            <div className="flex items-center gap-2 text-xs text-[#c9a227] font-medium">
                              <Star className="w-3.5 h-3.5 fill-[#c9a227]" />
                              مشاور برتر این دوره
                            </div>
                          </div>
                        )}
                      </div>
                    ))}
                  </div>
                </div>
              )}
            </div>
          </div>
        </div>
      </div>
    );
  }

  // Consultant view
  const myClients = clients.filter(c => c.consultantId === currentUser.id);
  const filteredClients = myClients.filter(c =>
    (c.name.includes(search) || c.phone.includes(search)) &&
    (statusFilter === "all" || c.followUpStatus === statusFilter)
  );

  const stats = {
    total: myClients.length,
    closed: myClients.filter(c => c.followUpStatus === "closed").length,
    negotiating: myClients.filter(c => c.followUpStatus === "negotiating").length,
    totalPayment: myClients.reduce((s, c) => s + c.paymentAmount, 0),
  };

  return (
    <div dir="rtl" className="min-h-screen bg-[#f5f6fa]" style={{ fontFamily: "Vazirmatn, sans-serif" }}>
      <header className="bg-[#1a2744] text-white sticky top-0 z-40">
        <div className="max-w-2xl mx-auto px-4 py-4 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <div className="w-9 h-9 bg-[#c9a227] rounded-lg flex items-center justify-center">
              <Building2 className="w-5 h-5 text-white" />
            </div>
            <div>
              <div className="font-bold text-sm leading-none">املاک ایوان</div>
              <div className="text-xs text-white/50 mt-0.5">پنل مشاور</div>
            </div>
          </div>
          <div className="flex items-center gap-3">
            <div className="flex items-center gap-2">
              <div className="w-8 h-8 bg-white/10 rounded-full flex items-center justify-center text-xs font-bold">
                {currentUser.initials}
              </div>
              <span className="text-sm text-white/80 hidden sm:inline">{currentUser.name}</span>
            </div>
            <button
              onClick={() => setCurrentUser(null)}
              className="text-white/60 hover:text-white transition-colors"
            >
              <LogOut className="w-4 h-4" />
            </button>
          </div>
        </div>
      </header>

      <div className="max-w-2xl mx-auto px-4 py-6">
        <div className="grid grid-cols-2 gap-3 mb-5 sm:grid-cols-4">
          {[
            { label: "کل مشتریان", value: stats.total, icon: Users, color: "text-[#1a2744]", bg: "bg-[#1a2744]/10" },
            { label: "قراردادها", value: stats.closed, icon: FileText, color: "text-emerald-600", bg: "bg-emerald-50" },
            { label: "در مذاکره", value: stats.negotiating, icon: MessageSquare, color: "text-purple-600", bg: "bg-purple-50" },
            { label: "واریزی", value: formatAmount(stats.totalPayment), icon: DollarSign, color: "text-[#c9a227]", bg: "bg-[#c9a227]/10" },
          ].map(stat => (
            <div key={stat.label} className="bg-white rounded-2xl p-4 border border-[#1a2744]/8 shadow-sm">
              <div className={`w-9 h-9 ${stat.bg} rounded-xl flex items-center justify-center mb-2`}>
                <stat.icon className={`w-4 h-4 ${stat.color}`} />
              </div>
              <div className="text-lg font-bold text-[#1a2744]">{stat.value}</div>
              <div className="text-xs text-gray-400">{stat.label}</div>
            </div>
          ))}
        </div>

        <div className="bg-white rounded-2xl border border-[#1a2744]/8 shadow-sm p-5 mb-20">
          <div className="flex items-center justify-between mb-4">
            <h2 className="font-bold text-[#1a2744]">مشتریان من</h2>
            <button
              onClick={() => setShowAddClient(true)}
              className="flex items-center gap-2 bg-[#1a2744] text-white text-sm px-4 py-2 rounded-xl hover:bg-[#243560] transition-colors"
            >
              <Plus className="w-4 h-4" />
              افزودن مشتری
            </button>
          </div>

          <div className="relative mb-4">
            <Search className="absolute right-3 top-1/2 -translate-y-1/2 w-4 h-4 text-gray-400" />
            <input
              type="text"
              value={search}
              onChange={e => setSearch(e.target.value)}
              placeholder="جستجو در مشتریان..."
              className="w-full pr-10 pl-4 py-2.5 rounded-xl bg-[#f0f2f8] border border-transparent focus:border-[#1a2744] focus:outline-none text-sm"
            />
          </div>

          <div className="flex gap-2 mb-4 overflow-x-auto pb-1">
            {([
              { key: "all", label: "همه" },
              { key: "waiting", label: "در انتظار" },
              { key: "called", label: "تماس شد" },
              { key: "negotiating", label: "مذاکره" },
              { key: "closed", label: "بسته شد" },
              { key: "rejected", label: "انصراف" },
            ] as const).map(f => (
              <button
                key={f.key}
                onClick={() => setStatusFilter(f.key)}
                className={`flex-shrink-0 text-xs px-3 py-1.5 rounded-full transition-colors font-medium ${
                  statusFilter === f.key
                    ? "bg-[#1a2744] text-white"
                    : "bg-[#f0f2f8] text-gray-500 hover:bg-gray-200"
                }`}
              >
                {f.label}
                {f.key !== "all" && (
                  <span className="mr-1 opacity-70">
                    ({myClients.filter(c => c.followUpStatus === f.key).length})
                  </span>
                )}
              </button>
            ))}
          </div>

          <div className="space-y-3">
            {filteredClients.map(client => (
              <div key={client.id} className="p-4 rounded-xl border border-gray-100 hover:border-[#1a2744]/20 transition-colors">
                <div className="flex items-start justify-between gap-3">
                  <div className="flex items-center gap-3 flex-1 min-w-0">
                    <div className="w-9 h-9 bg-[#f0f2f8] rounded-full flex items-center justify-center flex-shrink-0">
                      <User className="w-4 h-4 text-[#1a2744]" />
                    </div>
                    <div className="min-w-0">
                      <div className="font-semibold text-[#1a2744] text-sm">{client.name}</div>
                      <a href={`tel:${client.phone}`} className="text-xs text-gray-400 mt-0.5 flex items-center gap-1 hover:text-[#1a2744] transition-colors">
                        <Phone className="w-3 h-3" />
                        {client.phone}
                      </a>
                    </div>
                  </div>
                  <div className="flex items-center gap-2 flex-shrink-0">
                    <span className={`text-xs px-2.5 py-1 rounded-full font-medium ${STATUS_CLASSES[client.followUpStatus]}`}>
                      {STATUS_LABELS[client.followUpStatus]}
                    </span>
                    <button
                      onClick={() => setEditingClient({ ...client })}
                      className="p-1.5 text-gray-400 hover:text-[#1a2744] hover:bg-[#f0f2f8] rounded-lg transition-colors"
                    >
                      <Edit2 className="w-3.5 h-3.5" />
                    </button>
                    <button
                      onClick={() => handleDelete(client.id)}
                      className="p-1.5 text-gray-400 hover:text-red-500 hover:bg-red-50 rounded-lg transition-colors"
                    >
                      <Trash2 className="w-3.5 h-3.5" />
                    </button>
                  </div>
                </div>

                {client.comment && (
                  <p className="text-xs text-gray-500 mt-3 bg-gray-50 rounded-lg px-3 py-2 leading-relaxed">{client.comment}</p>
                )}

                {(client.contractAmount > 0 || client.paymentAmount > 0) && (
                  <div className="flex gap-4 mt-3 pt-3 border-t border-gray-100">
                    <div className="text-xs text-gray-500">قرارداد: <span className="font-semibold text-[#1a2744]">{formatAmount(client.contractAmount)}</span></div>
                    <div className="text-xs text-gray-500">واریز: <span className="font-semibold text-[#c9a227]">{formatAmount(client.paymentAmount)}</span></div>
                  </div>
                )}

                <div className="mt-3">
                  <select
                    value={client.followUpStatus}
                    onChange={e => {
                      const updated = { ...client, followUpStatus: e.target.value as FollowUpStatus };
                      setClients(prev => prev.map(c => c.id === client.id ? updated : c));
                    }}
                    className="text-xs bg-[#f0f2f8] border-none rounded-lg px-3 py-1.5 text-gray-600 focus:outline-none focus:ring-1 focus:ring-[#1a2744] cursor-pointer"
                  >
                    {Object.entries(STATUS_LABELS).map(([key, label]) => (
                      <option key={key} value={key}>{label}</option>
                    ))}
                  </select>
                </div>
              </div>
            ))}

            {filteredClients.length === 0 && (
              <div className="text-center py-12">
                <UserCheck className="w-10 h-10 text-gray-200 mx-auto mb-3" />
                <p className="text-gray-400 text-sm">مشتری‌ای یافت نشد</p>
                {myClients.length === 0 && (
                  <button onClick={() => setShowAddClient(true)} className="mt-4 text-[#1a2744] text-sm underline">
                    اولین مشتری را اضافه کنید
                  </button>
                )}
              </div>
            )}
          </div>
        </div>
      </div>

      {/* Add Client Modal */}
      {showAddClient && (
        <div className="fixed inset-0 z-50 flex items-end sm:items-center justify-center">
          <div className="absolute inset-0 bg-black/40 backdrop-blur-sm" onClick={() => setShowAddClient(false)} />
          <div className="relative bg-white w-full sm:max-w-md rounded-t-3xl sm:rounded-2xl p-6 shadow-2xl" dir="rtl">
            <div className="flex items-center justify-between mb-6">
              <h3 className="text-lg font-bold text-[#1a2744]">افزودن مشتری جدید</h3>
              <button onClick={() => setShowAddClient(false)} className="p-2 text-gray-400 hover:text-gray-600 rounded-xl hover:bg-gray-100 transition-colors">
                <X className="w-5 h-5" />
              </button>
            </div>
            <ClientForm
              data={newClient}
              onChange={setNewClient}
              onSubmit={handleAddClient}
              onCancel={() => setShowAddClient(false)}
              submitLabel="افزودن مشتری"
            />
          </div>
        </div>
      )}

      {/* Edit Client Modal */}
      {editingClient && (
        <div className="fixed inset-0 z-50 flex items-end sm:items-center justify-center">
          <div className="absolute inset-0 bg-black/40 backdrop-blur-sm" onClick={() => setEditingClient(null)} />
          <div className="relative bg-white w-full sm:max-w-md rounded-t-3xl sm:rounded-2xl p-6 shadow-2xl" dir="rtl">
            <div className="flex items-center justify-between mb-6">
              <h3 className="text-lg font-bold text-[#1a2744]">ویرایش مشتری</h3>
              <button onClick={() => setEditingClient(null)} className="p-2 text-gray-400 hover:text-gray-600 rounded-xl hover:bg-gray-100 transition-colors">
                <X className="w-5 h-5" />
              </button>
            </div>
            <ClientForm
              data={editingClient}
              onChange={(updated) => setEditingClient(prev => prev ? { ...prev, ...updated } : null)}
              onSubmit={handleSaveEdit}
              onCancel={() => setEditingClient(null)}
              submitLabel="ذخیره تغییرات"
            />
          </div>
        </div>
      )}
    </div>
  );
}

interface ClientFormData {
  name: string;
  phone: string;
  comment: string;
  followUpStatus: FollowUpStatus;
  contractAmount: number;
  paymentAmount: number;
}

function ClientForm({
  data, onChange, onSubmit, onCancel, submitLabel
}: {
  data: ClientFormData;
  onChange: (d: ClientFormData) => void;
  onSubmit: () => void;
  onCancel: () => void;
  submitLabel: string;
}) {
  return (
    <div className="space-y-4">
      <div>
        <label className="block text-sm font-medium text-[#1a2744] mb-1.5">نام و نام‌خانوادگی *</label>
        <input
          type="text"
          value={data.name}
          onChange={e => onChange({ ...data, name: e.target.value })}
          placeholder="مثال: محمد رضایی"
          className="w-full px-4 py-3 rounded-xl bg-[#f0f2f8] border border-transparent focus:border-[#1a2744] focus:outline-none text-sm"
        />
      </div>
      <div>
        <label className="block text-sm font-medium text-[#1a2744] mb-1.5">شماره موبایل *</label>
        <input
          type="tel"
          value={data.phone}
          onChange={e => onChange({ ...data, phone: e.target.value })}
          placeholder="مثال: 09123456789"
          className="w-full px-4 py-3 rounded-xl bg-[#f0f2f8] border border-transparent focus:border-[#1a2744] focus:outline-none text-sm"
          dir="ltr"
        />
      </div>
      <div>
        <label className="block text-sm font-medium text-[#1a2744] mb-1.5">وضعیت پیگیری</label>
        <select
          value={data.followUpStatus}
          onChange={e => onChange({ ...data, followUpStatus: e.target.value as FollowUpStatus })}
          className="w-full px-4 py-3 rounded-xl bg-[#f0f2f8] border border-transparent focus:border-[#1a2744] focus:outline-none text-sm"
        >
          {Object.entries(STATUS_LABELS).map(([key, label]) => (
            <option key={key} value={key}>{label}</option>
          ))}
        </select>
      </div>
      <div>
        <label className="block text-sm font-medium text-[#1a2744] mb-1.5">یادداشت و توضیحات</label>
        <textarea
          value={data.comment}
          onChange={e => onChange({ ...data, comment: e.target.value })}
          placeholder="جزئیات نیاز مشتری، بودجه، منطقه مورد نظر..."
          rows={3}
          className="w-full px-4 py-3 rounded-xl bg-[#f0f2f8] border border-transparent focus:border-[#1a2744] focus:outline-none text-sm resize-none leading-relaxed"
        />
      </div>
      {data.followUpStatus === "closed" && (
        <div className="grid grid-cols-2 gap-3">
          <div>
            <label className="block text-sm font-medium text-[#1a2744] mb-1.5">مبلغ قرارداد (تومان)</label>
            <input
              type="number"
              value={data.contractAmount || ""}
              onChange={e => onChange({ ...data, contractAmount: Number(e.target.value) })}
              placeholder="0"
              className="w-full px-4 py-3 rounded-xl bg-[#f0f2f8] border border-transparent focus:border-[#1a2744] focus:outline-none text-sm"
              dir="ltr"
            />
          </div>
          <div>
            <label className="block text-sm font-medium text-[#1a2744] mb-1.5">مبلغ واریزی (تومان)</label>
            <input
              type="number"
              value={data.paymentAmount || ""}
              onChange={e => onChange({ ...data, paymentAmount: Number(e.target.value) })}
              placeholder="0"
              className="w-full px-4 py-3 rounded-xl bg-[#f0f2f8] border border-transparent focus:border-[#1a2744] focus:outline-none text-sm"
              dir="ltr"
            />
          </div>
        </div>
      )}
      <div className="flex gap-3 pt-2">
        <button
          onClick={onSubmit}
          disabled={!data.name.trim() || !data.phone.trim()}
          className="flex-1 bg-[#1a2744] text-white font-semibold py-3 rounded-xl hover:bg-[#243560] transition-colors disabled:opacity-40 disabled:cursor-not-allowed"
        >
          {submitLabel}
        </button>
        <button
          onClick={onCancel}
          className="px-6 bg-gray-100 text-gray-600 font-medium py-3 rounded-xl hover:bg-gray-200 transition-colors"
        >
          انصراف
        </button>
      </div>
    </div>
  );
}
