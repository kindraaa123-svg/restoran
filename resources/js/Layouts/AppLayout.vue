<script setup>
import { Link, usePage, router } from '@inertiajs/vue3'
import { 
    LayoutDashboard, 
    Utensils, 
    Database, 
    ChevronDown, 
    Tags,
    Settings,
    LogOut,
    Plus,
    ShieldCheck,
    History,
    HardDriveDownload,
    Users as UsersIcon,
    MapPin,
    Terminal,
    UserCircle,
    BarChart3,
    DollarSign,
    Package,
    Layers,
    ClipboardList,
    Wallet,
    BookOpen,
    Menu as MenuIcon,
    X as XIcon,
    CreditCard,
    ChefHat,
    ListTodo,
    Trash2,
    Gift,
    Box
} from '@lucide/vue'
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { cn } from '@/lib/utils'
import LanguageToggle from '@/Components/shared/LanguageToggle.vue'
import RemoteScannerHandler from '@/Components/feature-specific/RemoteScannerHandler.vue'

const page = usePage()
const masterOpen = ref(false)
const productsOpen = ref(false)
const stocksOpen = ref(false)
const itemsOpen = ref(false)
const financeOpen = ref(false)
const systemOpen = ref(false)
const sidebarOpen = ref(true)
const isMobile = ref(false)

// UI Translations
const ui = computed(() => page.props.translations?.ui || {})

// Check window size to determine mobile state and set initial sidebar state
const checkWindowSize = () => {
    isMobile.value = window.innerWidth < 1024
    if (isMobile.value) {
        sidebarOpen.value = false
    } else {
        sidebarOpen.value = true
    }
}

onMounted(() => {
    checkWindowSize()
    window.addEventListener('resize', checkWindowSize)
})

onUnmounted(() => {
    window.removeEventListener('resize', checkWindowSize)
})

const toggleSidebar = () => {
    sidebarOpen.value = !sidebarOpen.value
}

const userPermissions = computed(() => page.props.auth?.user?.permissions || [])
const isSuperadmin = computed(() => page.props.auth?.user?.is_superadmin || false)

const hasPermission = (permission) => {
    if (!permission) return true
    if (isSuperadmin.value) return true
    return userPermissions.value.includes(permission)
}

const navigation = computed(() => [
    { name: ui.value.dashboard || 'Dashboard', href: route('dashboard'), icon: LayoutDashboard, current: page.url === '/', permission: 'dashboard.view' },
    { name: ui.value.payments || 'Payments',  href: route('payments.index'), icon: CreditCard, current: page.url.startsWith('/payments'), permission: 'payments.view' },
    { name: ui.value.kitchen || 'Kitchen',  href: route('kitchen.index'), icon: ChefHat, current: page.url.startsWith('/kitchen'), permission: 'kitchen.view' },
    { name: ui.value.menu_data || 'Menu Data', href: route('menu.index'), icon: Utensils, current: page.url.startsWith('/menu'), permission: 'menu.view' },
    { name: ui.value.packages || 'Packages', href: route('packages.index'), icon: Tags, current: page.url.startsWith('/packages'), permission: 'master.promotions.view' },
    { name: ui.value.promotions || 'Promotions', href: route('promotions.index'), icon: Gift, current: page.url.startsWith('/promotions'), permission: 'master.promotions.view' },
].filter(item => hasPermission(item.permission)))

const financeItems = computed(() => [
    { name: ui.value.operationals || 'Operationals', href: route('finance.operationals.index'), icon: Wallet, permission: 'finance.operationals.view' },
    { name: ui.value.reports || 'Reports', href: route('finance.reports'), icon: BarChart3, permission: 'finance.reports.view' },
    { name: ui.value.salaries || 'Salaries', href: route('finance.salaries.index'), icon: DollarSign, permission: 'finance.salaries.view' },
].filter(item => hasPermission(item.permission)).sort((a, b) => a.name.localeCompare(b.name)))

const masterItems = computed(() => [
    { name: ui.value.addons || 'Add-ons', href: route('master.addons.index'), icon: Plus, permission: 'master.addons.view' },
    { name: ui.value.branches || 'Branches', href: route('master.branches.index'), icon: MapPin, permission: 'master.branches.view' },
    { name: ui.value.categories || 'Categories', href: route('master.categories.index'), icon: Tags, permission: 'master.categories.view' },
    { name: ui.value.freebies || 'Freebies', href: route('master.freebies.index'), icon: Gift, permission: 'master.freebies.view' },
    { name: ui.value.tables || 'Tables', href: route('master.tables.index'), icon: Database, permission: 'master.tables.view' },
    { name: ui.value.users || 'Users', href: route('master.users.index'), icon: UsersIcon, permission: 'master.users.view' },
].filter(item => hasPermission(item.permission)).sort((a, b) => a.name.localeCompare(b.name)))

const productItems = computed(() => [
    { name: ui.value.products || 'Products', href: route('product.data-products.index'), icon: Package, permission: 'product.data-products.view' },
    { name: ui.value.product_stocks || 'Product Stocks', href: route('product.product-stocks.index'), icon: Box, permission: 'product.product-stocks.view' },
    { name: ui.value.product_logs || 'Product Logs', href: route('product.product-logs.index'), icon: ClipboardList, permission: 'product.product-logs.view' },
].filter(item => hasPermission(item.permission)).sort((a, b) => a.name.localeCompare(b.name)))

const stockItems = computed(() => [
    { name: ui.value.inventory_stock || 'Ingredient Stock', href: route('ingredient.ingredient-stocks.index'), icon: Layers, permission: 'ingredient.ingredient-stocks.view' },
    { name: ui.value.raw_ingredients || 'Ingredients', href: route('ingredient.data-ingredients.index'), icon: Package, permission: 'ingredient.ingredients.view' },
    { name: ui.value.ingredient_logs || 'Ingredient Logs', href: route('ingredient.ingredient-logs.index'), icon: ClipboardList, permission: 'ingredient.ingredient-logs.view' },
].filter(item => hasPermission(item.permission)).sort((a, b) => a.name.localeCompare(b.name)))

const itemItems = computed(() => [
    { name: ui.value.item_stock || 'Item Stock', href: route('item.item-stocks.index'), icon: Layers, permission: 'item.item-stocks.view' },
    { name: ui.value.items || 'Items', href: route('item.data-items.index'), icon: Package, permission: 'item.items.view' },
    { name: ui.value.item_logs || 'Item Logs', href: route('item.item-logs.index'), icon: ClipboardList, permission: 'item.item-logs.view' },
].filter(item => hasPermission(item.permission)).sort((a, b) => a.name.localeCompare(b.name)))

const systemItems = computed(() => [
    { name: ui.value.activity_log || 'Activity Log', href: route('system.activity-log'), icon: History, permission: 'system.activity-log.view' },
    { name: ui.value.backup_database || 'Backup Database', href: route('system.backup.database'), icon: HardDriveDownload, permission: 'system.backup.manage' },
    { name: ui.value.permissions || 'Permissions', href: route('system.permissions'), icon: ShieldCheck, permission: 'system.permissions.manage' },
    { name: ui.value.recycle_bin || 'Recycle Bin', href: route('system.recycle-bin.index'), icon: Trash2, permission: 'system.settings.manage' },
    { name: ui.value.system_settings || 'Settings', href: route('system.settings'), icon: Settings, permission: 'system.settings.manage' },
].filter(item => hasPermission(item.permission)).sort((a, b) => a.name.localeCompare(b.name)))

const canShowFinance = computed(() => financeItems.value.length > 0)
const canShowProducts = computed(() => productItems.value.length > 0)
const canShowStocks = computed(() => stockItems.value.length > 0)
const canShowItems = computed(() => itemItems.value.length > 0)
const canShowMaster = computed(() => masterItems.value.length > 0)
const canShowSystem = computed(() => systemItems.value.length > 0)
</script>

<template>
    <div class="flex h-screen bg-background overflow-hidden relative">
        <RemoteScannerHandler />
        <!-- Mobile Sidebar Overlay -->
        <transition
            enter-active-class="transition-opacity duration-300 ease-in-out"
            enter-from-class="opacity-0"
            enter-to-class="opacity-100"
            leave-active-class="transition-opacity duration-300 ease-in-out"
            leave-from-class="opacity-100"
            leave-to-class="opacity-0"
        >
            <div 
                v-if="isMobile && sidebarOpen" 
                class="fixed inset-0 bg-background/80 backdrop-blur-sm z-30 lg:hidden"
                @click="sidebarOpen = false"
            ></div>
        </transition>

        <!-- Sidebar -->
        <aside 
            :class="cn(
                'absolute lg:relative bg-white border-r border-[#E6E6E6] z-40 h-full transition-all duration-300 ease-in-out overflow-hidden shrink-0 flex flex-col',
                sidebarOpen ? 'w-[180px] translate-x-0 opacity-100' : 'w-0 -translate-x-full lg:translate-x-0 opacity-0'
            )"
        >
            <div 
                :class="cn(
                    'w-[180px] flex flex-col h-full shrink-0 transition-transform duration-300 ease-in-out',
                    sidebarOpen ? 'translate-x-0' : '-translate-x-12'
                )"
            >
                <div class="p-6 text-center border-b border-[#E6E6E6] relative">
                <!-- Close button for mobile -->
                <button 
                    @click="sidebarOpen = false" 
                    class="absolute top-4 right-4 p-2 rounded-lg bg-secondary text-muted-foreground hover:text-primary lg:hidden"
                >
                    <XIcon class="w-4 h-4" />
                </button>
                <Link :href="route('dashboard')" class="flex flex-col items-center justify-center gap-3">
                    <div class="w-12 h-12 bg-primary rounded-lg flex items-center justify-center text-primary-foreground font-black shadow-lg shadow-primary/20 text-xl overflow-hidden group hover:scale-105 transition-transform duration-300">
                        <img v-if="$page.props.system?.logo" :src="$page.props.system.logo" class="w-full h-full object-cover" />
                        <span v-else>{{ $page.props.system?.name?.charAt(0) || 'P' }}</span>
                    </div>
                    <div class="space-y-0.5">
                        <h2 class="text-sm font-bold tracking-tight text-primary uppercase leading-none">{{ $page.props.system?.name || 'POS System' }}</h2>
                    </div>
                </Link>
            </div>

            <nav class="flex-1 px-3 space-y-2 overflow-y-auto pt-4 no-scrollbar">
                <template v-for="item in navigation" :key="item.name">
                    <Link 
                        :href="item.href"
                        :class="cn(
                            'flex items-center gap-3 h-[40px] px-4 text-sm font-medium rounded-[4px] transition-all duration-200 group',
                            item.current 
                                ? 'bg-primary text-white' 
                                : 'text-[#666666] hover:bg-[#F5F5F5] hover:text-primary'
                        )"
                    >
                        <component :is="item.icon" class="w-[20px] h-[20px] shrink-0" />
                        {{ item.name }}
                    </Link>
                </template>

                <div v-if="canShowFinance || canShowStocks || canShowItems || canShowMaster || canShowSystem" class="pt-2 pb-1 px-4">
                    <p class="text-[10px] font-bold uppercase tracking-[0.1em] text-[#999999]">{{ ui.management || 'Management' }}</p>
                </div>

                <!-- Collapsible Sections with POS.COM style -->
                <div v-if="canShowFinance" class="space-y-1">
                    <button 
                        @click="financeOpen = !financeOpen"
                        :class="cn(
                            'w-full flex items-center justify-between h-[40px] px-4 text-sm font-medium rounded-[4px] transition-all group',
                            financeOpen ? 'text-primary' : 'text-[#666666] hover:bg-[#F5F5F5]'
                        )"
                    >
                        <div class="flex items-center gap-3">
                            <BarChart3 class="w-[20px] h-[20px] shrink-0" />
                            {{ ui.finance || 'Finance' }}
                        </div>
                        <ChevronDown 
                            :class="cn('w-4 h-4 transition-transform duration-200', financeOpen && 'rotate-180')" 
                        />
                    </button>
                    
                    <div v-if="financeOpen" class="pl-8 space-y-1 mt-1">
                        <template v-for="sub in financeItems" :key="sub.name">
                            <Link 
                                :href="sub.href"
                                class="flex items-center h-[32px] px-4 text-xs font-medium text-[#666666] rounded-[4px] hover:text-primary hover:bg-[#F5F5F5] transition-colors"
                            >
                                {{ sub.name }}
                            </Link>
                        </template>
                    </div>
                </div>

                <!-- Collapsible Products -->
                <div v-if="canShowProducts" class="space-y-1">
                    <button 
                        @click="productsOpen = !productsOpen"
                        :class="cn(
                            'w-full flex items-center justify-between h-[40px] px-4 text-sm font-medium rounded-[4px] transition-all group',
                            productsOpen ? 'text-primary' : 'text-[#666666] hover:bg-[#F5F5F5]'
                        )"
                    >
                        <div class="flex items-center gap-3">
                            <Package class="w-[20px] h-[20px] shrink-0" />
                            {{ ui.products || 'Products' }}
                        </div>
                        <ChevronDown 
                            :class="cn('w-4 h-4 transition-transform duration-200', productsOpen && 'rotate-180')" 
                        />
                    </button>
                    
                    <div v-if="productsOpen" class="pl-8 space-y-1 mt-1">
                        <template v-for="sub in productItems" :key="sub.name">
                            <Link 
                                :href="sub.href"
                                class="flex items-center h-[32px] px-4 text-xs font-medium text-[#666666] rounded-[4px] hover:text-primary hover:bg-[#F5F5F5] transition-colors"
                            >
                                {{ sub.name }}
                            </Link>
                        </template>
                    </div>
                </div>

                <!-- Collapsible Stocks (Ingredients) -->
                <div v-if="canShowStocks" class="space-y-1">
                    <button 
                        @click="stocksOpen = !stocksOpen"
                        :class="cn(
                            'w-full flex items-center justify-between h-[40px] px-4 text-sm font-medium rounded-[4px] transition-all group',
                            stocksOpen ? 'text-primary' : 'text-[#666666] hover:bg-[#F5F5F5]'
                        )"
                    >
                        <div class="flex items-center gap-3">
                            <Utensils class="w-[20px] h-[20px] shrink-0" />
                            {{ ui.ingredients_menu || 'Ingredients' }}
                        </div>
                        <ChevronDown 
                            :class="cn('w-4 h-4 transition-transform duration-200', stocksOpen && 'rotate-180')" 
                        />
                    </button>
                    
                    <div v-if="stocksOpen" class="pl-8 space-y-1 mt-1">
                        <template v-for="sub in stockItems" :key="sub.name">
                            <Link 
                                :href="sub.href"
                                class="flex items-center h-[32px] px-4 text-xs font-medium text-[#666666] rounded-[4px] hover:text-primary hover:bg-[#F5F5F5] transition-colors"
                            >
                                {{ sub.name }}
                            </Link>
                        </template>
                    </div>
                </div>

                <!-- Collapsible Items -->
                <div v-if="canShowItems" class="space-y-1">
                    <button 
                        @click="itemsOpen = !itemsOpen"
                        :class="cn(
                            'w-full flex items-center justify-between h-[40px] px-4 text-sm font-medium rounded-[4px] transition-all group',
                            itemsOpen ? 'text-primary' : 'text-[#666666] hover:bg-[#F5F5F5]'
                        )"
                    >
                        <div class="flex items-center gap-3">
                            <Layers class="w-[20px] h-[20px] shrink-0" />
                            {{ ui.items || 'Items' }}
                        </div>
                        <ChevronDown 
                            :class="cn('w-4 h-4 transition-transform duration-200', itemsOpen && 'rotate-180')" 
                        />
                    </button>
                    
                    <div v-if="itemsOpen" class="pl-8 space-y-1 mt-1">
                        <template v-for="sub in itemItems" :key="sub.name">
                            <Link 
                                :href="sub.href"
                                class="flex items-center h-[32px] px-4 text-xs font-medium text-[#666666] rounded-[4px] hover:text-primary hover:bg-[#F5F5F5] transition-colors"
                            >
                                {{ sub.name }}
                            </Link>
                        </template>
                    </div>
                </div>

                <!-- Collapsible Master Data -->
                <div v-if="canShowMaster" class="space-y-1">
                    <button 
                        @click="masterOpen = !masterOpen"
                        :class="cn(
                            'w-full flex items-center justify-between h-[40px] px-4 text-sm font-medium rounded-[4px] transition-all group',
                            masterOpen ? 'text-primary' : 'text-[#666666] hover:bg-[#F5F5F5]'
                        )"
                    >
                        <div class="flex items-center gap-3">
                            <Database class="w-[20px] h-[20px] shrink-0" />
                            {{ ui.master_data || 'Master Data' }}
                        </div>
                        <ChevronDown 
                            :class="cn('w-4 h-4 transition-transform duration-200', masterOpen && 'rotate-180')" 
                        />
                    </button>
                    
                    <div v-if="masterOpen" class="pl-8 space-y-1 mt-1">
                        <template v-for="sub in masterItems" :key="sub.name">
                            <Link 
                                :href="sub.href"
                                class="flex items-center h-[32px] px-4 text-xs font-medium text-[#666666] rounded-[4px] hover:text-primary hover:bg-[#F5F5F5] transition-colors"
                            >
                                {{ sub.name }}
                            </Link>
                        </template>
                    </div>
                </div>

                <!-- Collapsible System -->
                <div v-if="canShowSystem" class="space-y-1">
                    <button 
                        @click="systemOpen = !systemOpen"
                        :class="cn(
                            'w-full flex items-center justify-between h-[40px] px-4 text-sm font-medium rounded-[4px] transition-all group',
                            systemOpen ? 'text-primary' : 'text-[#666666] hover:bg-[#F5F5F5]'
                        )"
                    >
                        <div class="flex items-center gap-3">
                            <Terminal class="w-[20px] h-[20px] shrink-0" />
                            {{ ui.system || 'System' }}
                        </div>
                        <ChevronDown 
                            :class="cn('w-4 h-4 transition-transform duration-200', systemOpen && 'rotate-180')" 
                        />
                    </button>
                    
                    <div v-if="systemOpen" class="pl-8 space-y-1 mt-1">
                        <template v-for="sub in systemItems" :key="sub.name">
                            <Link 
                                :href="sub.href"
                                class="flex items-center h-[32px] px-4 text-xs font-medium text-[#666666] rounded-[4px] hover:text-primary hover:bg-[#F5F5F5] transition-colors"
                            >
                                {{ sub.name }}
                            </Link>
                        </template>
                    </div>
                </div>
            </nav>
            </div>
        </aside>

        <!-- Main Content Area -->
        <main class="flex-1 flex flex-col min-w-0 bg-[#F5F5F5] overflow-y-auto transition-all duration-300">
            <!-- Topbar with Toggle -->
            <header class="bg-white border-b border-[#E6E6E6] sticky top-0 z-20 px-6 py-3 flex items-center gap-4">
                <button 
                    @click="toggleSidebar" 
                    class="p-2 rounded-[6px] bg-[#F5F5F5] text-[#666666] hover:bg-[#EFEFEF] transition-colors"
                >
                    <MenuIcon class="w-5 h-5" />
                </button>
                <div class="min-w-0 flex-1">
                    <h1 class="text-sm font-semibold text-[#2D2D2D] truncate">
                        {{ navigation.find(n => n.current)?.name || financeItems.find(n => $page.url.includes(n.href))?.name || productItems.find(n => $page.url.includes(n.href))?.name || stockItems.find(n => $page.url.includes(n.href))?.name || masterItems.find(n => $page.url.includes(n.href))?.name || systemItems.find(n => $page.url.includes(n.href))?.name || ui.dashboard || 'Dashboard' }}
                    </h1>
                </div>

                <div class="flex items-center gap-2">
                    <LanguageToggle />
                    
                    <div class="h-6 w-[1px] bg-[#E6E6E6] mx-1"></div>

                    <Link 
                        :href="route('profile')"
                        class="flex items-center gap-2 px-3 h-9 rounded-[6px] hover:bg-[#F5F5F5] transition-all group"
                        title="Profile"
                    >
                        <UserCircle class="w-5 h-5 text-[#666666] group-hover:text-primary" />
                        <span class="hidden sm:inline text-xs font-semibold text-[#2D2D2D]">{{ $page.props.auth?.user?.name || 'Staff' }}</span>
                    </Link>

                    <Link 
                        :href="route('logout')" 
                        method="post" 
                        as="button"
                        class="p-2 rounded-[6px] text-[#666666] hover:bg-[#FFE6E6] hover:text-[#D9534F] transition-all"
                        title="Logout"
                    >
                        <LogOut class="w-5 h-5" />
                    </Link>
                </div>
            </header>

            <div class="p-6 max-w-[1200px] w-full flex-1 mx-auto">
                <slot />
            </div>

            <!-- Global Footer -->
            <footer class="w-full py-4 px-8 border-t border-[#E6E6E6] bg-white mt-auto">
                <p class="text-[11px] font-medium text-[#999999] text-center">
                    &copy; {{ new Date().getFullYear() }} {{ $page.props.system?.name || ui.pos_system || 'POS System' }}
                </p>
            </footer>
        </main>
    </div>
</template>

<style scoped>
.no-scrollbar::-webkit-scrollbar {
    display: none;
}
.no-scrollbar {
    -ms-overflow-style: none;
    scrollbar-width: none;
}
</style>
