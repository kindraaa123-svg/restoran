<script setup>
import AppLayout from '@/Layouts/AppLayout.vue'
import { Head, usePage, Link } from '@inertiajs/vue3'
import Card from '@/Components/ui/Card.vue'
import Button from '@/Components/ui/Button.vue'
import NewsletterCard from '@/Components/ui/NewsletterCard.vue'
import { 
    TrendingUp, 
    Users, 
    ShoppingBag, 
    ArrowUpRight,
    DollarSign,
    BarChart3,
    Utensils,
    Package,
    ClipboardList,
    Plus,
    LayoutDashboard,
    Calendar,
    ChevronRight,
    Search
} from '@lucide/vue'
import { ref, computed, onMounted, onUnmounted } from 'vue'

defineOptions({ layout: AppLayout })

const page = usePage()
const props = defineProps({
    income: { type: Number, default: 0 },
    chartData: { type: Object, default: () => ({ labels: [], series: [] }) },
    stats: { type: Object, default: () => ({ totalOrders: 0, todayOrders: 0 }) },
    errors: Object,
    auth: Object,
    ziggy: Object,
    system: Object,
    locale: String,
    translations: Object,
})

const ui = computed(() => page.props.translations?.ui || {})

const formatPrice = (price) => {
    return new Intl.NumberFormat(page.props.locale === 'id' ? 'id-ID' : 'en-US', {
        style: 'currency',
        currency: 'IDR',
        minimumFractionDigits: 0,
    }).format(price || 0)
}

const quickActions = computed(() => [
    { name: ui.value.new_order || 'New Order', description: 'Start a fresh customer transaction', icon: Plus, href: route('payments.index'), color: 'bg-primary text-white' },
    { name: ui.value.kitchen || 'Kitchen', description: 'Monitor and process orders', icon: Utensils, href: route('kitchen.index'), color: 'bg-white text-primary border-2 border-primary' },
    { name: ui.value.inventory || 'Inventory', description: 'Manage stocks and supplies', icon: Package, href: route('product.data-products.index'), color: 'bg-white text-primary border border-border' },
    { name: ui.value.reports || 'Reports', description: 'Analyze financial performance', icon: BarChart3, href: route('finance.reports'), color: 'bg-white text-primary border border-border' },
])

const isMobileView = ref(false)
const checkViewSize = () => {
    isMobileView.value = window.innerWidth < 768
}

onMounted(() => {
    checkViewSize()
    window.addEventListener('resize', checkViewSize)
})

onUnmounted(() => {
    window.removeEventListener('resize', checkViewSize)
})

const chartOptions = computed(() => ({
    chart: {
        id: 'revenue-chart',
        toolbar: { show: false },
        zoom: { enabled: false },
        fontFamily: 'inherit',
    },
    colors: ['#16658F'],
    dataLabels: { enabled: false },
    stroke: { curve: 'smooth', width: 3 },
    fill: {
        type: 'gradient',
        gradient: {
            shadeIntensity: 1,
            opacityFrom: 0.4,
            opacityTo: 0.05,
            stops: [0, 90, 100]
        }
    },
    xaxis: {
        categories: props.chartData?.labels || [],
        axisBorder: { show: false },
        axisTicks: { show: false },
        labels: {
            style: { colors: '#666666', fontWeight: 500, fontSize: '10px' },
            rotate: isMobileView.value ? -45 : 0,
        }
    },
    yaxis: {
        labels: {
            formatter: (val) => formatPrice(val),
            style: { colors: '#666666', fontWeight: 500, fontSize: '10px' }
        }
    },
    grid: {
        borderColor: '#E6E6E6',
        strokeDashArray: 4,
    },
    tooltip: {
        theme: 'light',
        y: { formatter: (val) => formatPrice(val) }
    }
}))

const series = computed(() => [{
    name: ui.value.revenue || 'Revenue',
    data: props.chartData?.series || []
}])

const greeting = computed(() => {
    const hour = new Date().getHours()
    if (hour < 12) return ui.value.good_morning || 'Good Morning'
    if (hour < 18) return ui.value.good_afternoon || 'Good Afternoon'
    return ui.value.good_evening || 'Good Evening'
})
</script>

<template>
    <Head :title="ui.dashboard || 'Home'" />
    
    <div class="max-w-7xl mx-auto space-y-8 pb-24">
        <!-- Hero Greeting Section -->
        <div class="relative rounded-2xl overflow-hidden bg-white border border-[#E6E6E6] p-8 lg:p-12 shadow-sm">
            <div class="absolute top-0 right-0 w-64 h-64 bg-primary/5 rounded-full -mr-20 -mt-20 blur-3xl"></div>
            <div class="absolute bottom-0 left-0 w-48 h-48 bg-accent/10 rounded-full -ml-10 -mb-10 blur-2xl"></div>
            
            <div class="relative z-10 flex flex-col lg:flex-row lg:items-center justify-between gap-8">
                <div class="space-y-3">
                    <div class="flex items-center gap-2 text-primary font-bold uppercase tracking-widest text-xs">
                        <Calendar class="w-4 h-4" />
                        {{ new Date().toLocaleDateString($page.props.locale === 'id' ? 'id-ID' : 'en-US', { weekday: 'long', day: 'numeric', month: 'long' }) }}
                    </div>
                    <h1 class="text-3xl lg:text-4xl font-black text-[#2D2D2D] leading-tight">
                        {{ greeting }},<br />
                        <span class="text-primary">{{ $page.props.auth.user?.name }}</span>
                    </h1>
                    <p class="text-sm text-[#666666] max-w-md leading-relaxed">
                        Ready to manage your restaurant today? All systems are online and performing at peak capacity.
                    </p>
                </div>
                
                <div class="flex flex-col sm:flex-row gap-4">
                    <Button :href="route('payments.index')" class="h-14 px-8 rounded-xl shadow-lg shadow-primary/20 gap-3 group">
                        <ShoppingBag class="w-5 h-5 group-hover:scale-110 transition-transform" />
                        <span class="uppercase tracking-widest text-xs font-bold">{{ ui.start_ordering || 'Start New Order' }}</span>
                    </Button>
                    <Button variant="secondary" :href="route('kitchen.index')" class="h-14 px-8 rounded-xl gap-3">
                        <Utensils class="w-5 h-5" />
                        <span class="uppercase tracking-widest text-xs font-bold">{{ ui.view_kitchen || 'View Kitchen' }}</span>
                    </Button>
                </div>
            </div>
        </div>

        <!-- Quick Action Grid -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <Link v-for="action in quickActions" :key="action.name" :href="action.href" class="group">
                <Card :class="['h-full transition-all duration-300 hover:scale-[1.02] hover:shadow-xl', action.color]">
                    <div class="p-6 space-y-4">
                        <div :class="['w-12 h-12 rounded-xl flex items-center justify-center transition-colors', action.color.includes('bg-primary') ? 'bg-white/20' : 'bg-primary/10']">
                            <component :is="action.icon" class="w-6 h-6" />
                        </div>
                        <div>
                            <h3 class="font-bold uppercase tracking-wider text-sm">{{ action.name }}</h3>
                            <p :class="['text-[10px] mt-1', action.color.includes('bg-primary') ? 'text-white/60' : 'text-[#666666]']">{{ action.description }}</p>
                        </div>
                        <div class="flex justify-end pt-2">
                            <div :class="['w-8 h-8 rounded-full flex items-center justify-center transition-all group-hover:translate-x-1', action.color.includes('bg-primary') ? 'bg-white/10' : 'bg-[#F5F5F5]']">
                                <ChevronRight class="w-4 h-4" />
                            </div>
                        </div>
                    </div>
                </Card>
            </Link>
        </div>

        <!-- Insights & More -->
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
            <!-- Left: Sales Chart -->
            <div class="lg:col-span-2 space-y-6">
                <div class="flex items-center justify-between px-2">
                    <h2 class="text-sm font-bold text-[#2D2D2D] uppercase tracking-widest flex items-center gap-2">
                        <TrendingUp class="w-4 h-4 text-primary" />
                        {{ ui.revenue_performance || 'Revenue Performance' }}
                    </h2>
                    <Link :href="route('finance.reports')" class="text-[10px] font-bold text-primary uppercase tracking-widest hover:underline flex items-center gap-1">
                        Full Report <ChevronRight class="w-3 h-3" />
                    </Link>
                </div>
                
                <Card class="p-6 bg-white border border-[#E6E6E6]">
                    <div class="h-[300px]">
                        <apexchart
                            v-if="series[0].data.length > 0"
                            type="area"
                            height="100%"
                            :options="chartOptions"
                            :series="series"
                        />
                    </div>
                </Card>
            </div>

            <!-- Right: Secondary Content -->
            <div class="space-y-6">
                <h2 class="text-sm font-bold text-[#2D2D2D] uppercase tracking-widest px-2">
                    Insights
                </h2>
                
                <Card class="bg-white border border-[#E6E6E6]">
                    <div class="p-6 space-y-6">
                        <div class="flex items-center justify-between">
                            <div class="space-y-1">
                                <p class="text-[10px] font-bold text-[#666666] uppercase tracking-wider">Today's Revenue</p>
                                <p class="text-2xl font-black text-primary">{{ formatPrice(props.income) }}</p>
                            </div>
                            <div class="p-3 bg-[#30C55D]/10 text-[#30C55D] rounded-full">
                                <DollarSign class="w-6 h-6" />
                            </div>
                        </div>
                        
                        <div class="grid grid-cols-2 gap-4">
                            <div class="p-4 rounded-xl bg-[#F5F5F5] border border-[#E6E6E6]">
                                <p class="text-[9px] font-bold text-[#666666] uppercase">Total Orders</p>
                                <p class="text-lg font-black text-[#2D2D2D]">{{ props.stats?.totalOrders || 0 }}</p>
                            </div>
                            <div class="p-4 rounded-xl bg-[#F5F5F5] border border-[#E6E6E6]">
                                <p class="text-[9px] font-bold text-[#666666] uppercase">Today's Guests</p>
                                <p class="text-lg font-black text-[#2D2D2D]">{{ props.stats?.todayOrders || 0 }}</p>
                            </div>
                        </div>
                    </div>
                </Card>

                <NewsletterCard 
                    title="Need Help?" 
                    description="Our support team is available 24/7 to help you optimize your restaurant management."
                    buttonText="Contact Support"
                />
            </div>
        </div>
    </div>
</template>

<style scoped>
/* Optional styling */
</style>
