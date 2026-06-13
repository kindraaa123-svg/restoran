<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { Head, router, usePage, usePoll } from '@inertiajs/vue3'
import { 
    ChefHat, 
    CheckCircle2, 
    Clock, 
    ListTodo,
    BellRing,
    MessageSquareText,
    Volume2,
    UtensilsCrossed,
    Timer,
    AlertCircle,
    User,
    ArrowRight
} from '@lucide/vue'
import AppLayout from '@/Layouts/AppLayout.vue'

const page = usePage()
const props = defineProps({
    pendingOrders: Array,
    completedOrders: Array,
    totalPending: Number,
    currentLimit: Number,
    errors: Object,
    auth: Object,
    ziggy: Object,
    system: Object,
    locale: String,
    translations: Object,
})

const ui = computed(() => page.props.translations?.ui || {})

// Polling every 5 seconds to keep the queue fresh
usePoll(5000, {
    only: ['pendingOrders', 'completedOrders', 'totalPending'],
    data: { limit: props.currentLimit },
})

const loadMore = () => {
    router.get(route('kitchen.index'), { limit: props.currentLimit + 10 }, {
        preserveScroll: true,
        preserveState: true,
        only: ['pendingOrders', 'totalPending', 'currentLimit']
    })
}

const markAsReady = (orderId) => {
    router.post(route('kitchen.complete', orderId), {}, {
        preserveScroll: true
    })
}

const startCooking = (orderId) => {
    router.post(route('kitchen.start', orderId), {}, {
        preserveScroll: true
    })
}

const speakOrder = (order) => {
    const synth = window.speechSynthesis
    if (!synth) {
        alert('Text-to-speech not supported in this browser.')
        return
    }

    synth.cancel()
    const currentLocale = page.props.locale === 'id' ? 'id-ID' : 'en-US'
    
    let text = ''
    if (page.props.locale === 'id') {
        text = `Pesanan baru untuk meja ${order.tableName}. `
        order.items.forEach(item => {
            text += `${item.quantity} porsi ${item.name}. `
            if (item.note) text += `Catatan item: ${item.note}. `
        })
        if (order.note) text += `Catatan pesanan: ${order.note}.`
    } else {
        text = `New order for table ${order.tableName}. `
        order.items.forEach(item => {
            text += `${item.quantity} quantity of ${item.name}. `
            if (item.note) text += `Item note: ${item.note}. `
        })
        if (order.note) text += `Order note: ${order.note}.`
    }

    const utterance = new SpeechSynthesisUtterance(text)
    utterance.lang = currentLocale
    utterance.rate = 0.9
    utterance.pitch = 1
    synth.speak(utterance)
}

const activeMobileTab = ref('active') // 'active' or 'history'

const getWaitTime = (orderTime) => {
    let start;
    const timeVal = Number(orderTime);
    if (!isNaN(timeVal) && timeVal > 0) {
        // If it's a unix timestamp (seconds), multiply by 1000 for JS
        start = new Date(timeVal < 10000000000 ? timeVal * 1000 : timeVal);
    } else {
        start = new Date(orderTime);
    }
    
    if (isNaN(start.getTime())) return 0;

    const now = new Date()
    const diff = Math.floor((now - start) / 1000 / 60)
    return Math.max(0, diff)
}
</script>

<template>
    <AppLayout>
        <Head :title="ui.kitchen_dashboard || 'Kitchen Dashboard'" />

        <div class="flex flex-col h-screen -mx-4 -mt-4 lg:mx-0 lg:mt-0 bg-[#F8FAFC] overflow-hidden font-sans">
            <!-- HEADER / STATS -->
            <div class="bg-white border-b border-secondary/30 p-4 lg:px-8 lg:py-4 flex items-center justify-between shrink-0">
                <div class="flex items-center gap-4">
                    <div class="w-10 h-10 rounded-xl bg-primary flex items-center justify-center text-white">
                        <UtensilsCrossed class="w-5 h-5" />
                    </div>
                    <div>
                        <h1 class="text-lg font-black tracking-tight text-foreground uppercase leading-none">{{ ui.cooking_queue || 'Cooking Queue' }}</h1>
                        <p class="text-[10px] font-bold text-muted-foreground uppercase tracking-widest mt-1">{{ pendingOrders.length }} Pending Tickets</p>
                    </div>
                </div>

                <!-- MOBILE TABS -->
                <div class="lg:hidden flex bg-secondary/30 p-1 rounded-xl w-48">
                    <button 
                        @click="activeMobileTab = 'active'"
                        :class="['flex-1 py-1.5 text-[9px] font-black uppercase tracking-widest rounded-lg transition-all', activeMobileTab === 'active' ? 'bg-white text-primary shadow-sm' : 'text-muted-foreground']"
                    >
                        Active
                    </button>
                    <button 
                        @click="activeMobileTab = 'history'"
                        :class="['flex-1 py-1.5 text-[9px] font-black uppercase tracking-widest rounded-lg transition-all', activeMobileTab === 'history' ? 'bg-white text-primary shadow-sm' : 'text-muted-foreground']"
                    >
                        History
                    </button>
                </div>

                <div class="hidden lg:flex items-center gap-4">
                    <div class="flex items-center gap-2 px-3 py-1.5 bg-green-50 text-green-600 rounded-lg border border-green-100">
                        <div class="w-1.5 h-1.5 rounded-full bg-green-500 animate-pulse"></div>
                        <span class="text-[9px] font-black uppercase tracking-widest">Live</span>
                    </div>
                    <button class="p-2 text-muted-foreground hover:text-primary transition-colors">
                        <Clock class="w-5 h-5" />
                    </button>
                </div>
            </div>

            <!-- MAIN BOARD -->
            <div class="flex-1 flex flex-col lg:flex-row overflow-hidden p-4 lg:p-8 gap-8">
                
                <!-- ACTIVE TICKETS COLUMN -->
                <div 
                    :class="[
                        'flex-1 flex flex-col gap-6 overflow-hidden transition-all',
                        activeMobileTab === 'active' ? 'flex' : 'hidden lg:flex'
                    ]"
                >
                    <div class="flex-1 overflow-y-auto no-scrollbar pb-20">
                        <div v-if="pendingOrders.length === 0" class="w-full h-full flex flex-col items-center justify-center text-muted-foreground/30 space-y-4 py-20">
                            <CheckCircle2 class="w-16 h-16 text-primary/10" />
                            <p class="text-[10px] font-black uppercase tracking-widest">{{ ui.no_active_cooking || 'Kitchen is Clear' }}</p>
                        </div>

                        <div v-else class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-2 2xl:grid-cols-3 gap-8 items-start">
                            <div 
                                v-for="order in pendingOrders" 
                                :key="order.id" 
                                class="bg-white rounded-[2.5rem] shadow-xl shadow-black/[0.02] border border-secondary/50 flex flex-col hover:border-primary/30 transition-all group overflow-hidden"
                            >
                                <!-- Ticket Header -->
                                <div class="p-6 pb-4 space-y-4 shrink-0">
                                    <div class="flex justify-between items-start">
                                        <div class="space-y-1">
                                            <span class="text-[9px] font-black text-muted-foreground/60 uppercase tracking-widest">Table / Order</span>
                                            <div class="flex items-center gap-3">
                                                <h3 class="text-3xl font-black text-primary leading-none">{{ order.tableName }}</h3>
                                                <button @click="speakOrder(order)" class="text-muted-foreground hover:text-primary transition-colors">
                                                    <Volume2 class="w-5 h-5" />
                                                </button>
                                            </div>
                                        </div>
                                        <div :class="['px-3 py-1.5 rounded-xl text-[10px] font-black uppercase tracking-widest', order.orderType === 'Take Away' ? 'bg-amber-100 text-amber-700' : 'bg-blue-100 text-blue-700']">
                                            {{ order.orderType === 'Take Away' ? 'Take Away' : 'Eat In' }}
                                        </div>
                                    </div>

                                    <div class="flex items-center justify-between border-t border-secondary/30 pt-4">
                                        <div class="flex items-center gap-2">
                                            <User class="w-3.5 h-3.5 text-muted-foreground" />
                                            <span class="text-[11px] font-bold text-muted-foreground uppercase tracking-wider">{{ order.name || 'Guest' }}</span>
                                        </div>
                                        <div class="flex flex-col items-end">
                                            <span :class="['text-[11px] font-black leading-none uppercase tracking-tighter', getWaitTime(order.orderTime) > 15 ? 'text-destructive animate-pulse' : 'text-primary']">
                                                {{ getWaitTime(order.orderTime) }}M
                                            </span>
                                            <span class="text-[8px] font-bold text-muted-foreground uppercase tracking-widest mt-0.5">Ago</span>
                                        </div>
                                    </div>
                                </div>

                                <!-- Ticket Items -->
                                <div class="px-6 py-2 space-y-4">
                                    <div v-for="item in order.items" :key="item.id" class="flex gap-4">
                                        <div class="w-12 h-12 rounded-2xl bg-[#F8FAFC] border border-secondary/30 flex items-center justify-center text-xl font-black text-primary shrink-0">
                                            {{ item.quantity }}
                                        </div>
                                        
                                        <div class="flex-1 pt-1 min-w-0">
                                            <h4 class="text-base font-black text-foreground uppercase leading-none tracking-tight mb-1">{{ item.name }}</h4>
                                            
                                            <div v-if="item.addons?.length" class="flex flex-wrap gap-1 mb-2">
                                                <span v-for="addon in item.addons" :key="addon" class="text-[8px] font-bold text-muted-foreground uppercase tracking-widest">
                                                    + {{ addon }}
                                                </span>
                                            </div>

                                            <div v-if="item.note" class="mb-2 bg-amber-50/50 p-2 rounded-xl border border-amber-100/50">
                                                <p class="text-[9px] font-bold text-amber-800 italic">"{{ item.note }}"</p>
                                            </div>

                                            <div v-if="item.is_package" class="pl-2 border-l-2 border-primary/20 space-y-1.5 my-2">
                                                <div v-for="sub in item.sub_items" :key="sub.name" class="flex flex-col">
                                                    <span class="text-[10px] font-bold text-foreground uppercase tracking-tight">• {{ sub.quantity }}x {{ sub.name }}</span>
                                                    <div v-if="sub.addons?.length" class="flex flex-wrap gap-1 ml-3 mt-0.5">
                                                        <span v-for="addon in sub.addons" :key="addon" class="text-[8px] font-bold text-muted-foreground uppercase tracking-widest">
                                                            + {{ addon }}
                                                        </span>
                                                    </div>
                                                </div>
                                            </div>
                                        </div>
                                    </div>

                                    <div v-if="order.note" class="mt-4 p-4 rounded-3xl bg-destructive/5 border border-destructive/10 relative overflow-hidden">
                                        <div class="absolute top-0 left-0 w-1 h-full bg-destructive"></div>
                                        <div class="flex items-center gap-2 text-destructive mb-2">
                                            <AlertCircle class="w-3.5 h-3.5" />
                                            <span class="text-[9px] font-black uppercase tracking-widest">Special Instruction</span>
                                        </div>
                                        <p class="text-xs font-black text-destructive leading-tight italic uppercase">"{{ order.note }}"</p>
                                    </div>
                                </div>

                                <!-- Ticket Action -->
                                <div class="p-6 pt-4 mt-auto shrink-0">
                                    <button 
                                        v-if="order.status === 'Cooking'"
                                        @click="markAsReady(order.id)"
                                        class="w-full h-14 bg-white border-2 border-green-500 text-green-600 hover:bg-green-500 hover:text-white rounded-2xl flex items-center justify-center gap-3 transition-all active:scale-95 group/btn shadow-lg shadow-green-500/5 font-black uppercase tracking-widest text-xs"
                                    >
                                        {{ ui.mark_as_ready || 'Mark as Ready' }}
                                        <ArrowRight class="w-4 h-4 group-hover/btn:translate-x-1 transition-transform" />
                                    </button>
                                    <button 
                                        v-else
                                        @click="startCooking(order.id)"
                                        class="w-full h-14 bg-white border-2 border-primary text-primary hover:bg-primary hover:text-white rounded-2xl flex items-center justify-center gap-3 transition-all active:scale-95 group/btn shadow-lg shadow-primary/5 font-black uppercase tracking-widest text-xs"
                                    >
                                        {{ ui.start_cooking || 'Start Cooking' }}
                                        <ChefHat class="w-4 h-4 group-hover/btn:scale-110 transition-transform" />
                                    </button>
                                </div>
                            </div>
                        </div>

                        <!-- Load More -->
                        <div v-if="totalPending > pendingOrders.length" class="mt-12 flex justify-center">
                            <button @click="loadMore" class="px-10 py-4 bg-white border-2 border-primary/20 text-primary font-black uppercase tracking-widest text-[10px] rounded-3xl hover:bg-primary hover:text-white transition-all shadow-md">
                                Load More Orders ({{ totalPending - pendingOrders.length }} remaining)
                            </button>
                        </div>
                    </div>
                </div>

                <!-- HISTORY COLUMN (DESKTOP) -->
                <div 
                    :class="[
                        'w-80 flex flex-col gap-6 overflow-hidden transition-all shrink-0',
                        activeMobileTab === 'history' ? 'flex w-full' : 'hidden lg:flex'
                    ]"
                >
                    <div class="flex items-center gap-2 shrink-0">
                        <ListTodo class="w-4 h-4 text-muted-foreground" />
                        <h2 class="text-xs font-black uppercase tracking-widest text-muted-foreground">{{ ui.served_today || 'Recent History' }}</h2>
                    </div>

                    <div class="flex-1 overflow-y-auto no-scrollbar space-y-4 pb-10">
                        <div v-if="completedOrders.length === 0" class="h-full flex flex-col items-center justify-center text-muted-foreground/10">
                            <Clock class="w-12 h-12" />
                        </div>

                        <div 
                            v-for="order in completedOrders" 
                            :key="order.id"
                            class="bg-white p-5 rounded-3xl border border-secondary/50 shadow-sm hover:border-primary/20 transition-all group"
                        >
                            <div class="flex justify-between items-start mb-4">
                                <div>
                                    <h4 class="text-lg font-black text-primary uppercase leading-none">{{ order.tableName }}</h4>
                                    <p class="text-[9px] font-bold text-muted-foreground uppercase tracking-widest mt-1">{{ order.name || 'Guest' }}</p>
                                </div>
                                <div class="w-8 h-8 rounded-xl bg-green-50 text-green-500 flex items-center justify-center group-hover:bg-green-500 group-hover:text-white transition-all">
                                    <CheckCircle2 class="w-4 h-4" />
                                </div>
                            </div>
                            
                            <div class="flex items-center justify-between text-[10px] font-black text-muted-foreground/40 uppercase tracking-widest border-t border-secondary/30 pt-3">
                                <span class="flex items-center gap-1.5"><Timer class="w-3 h-3" /> {{ new Date(order.completionTime).toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'}) }}</span>
                                <span class="bg-secondary/50 px-2 py-0.5 rounded-lg">Served</span>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </AppLayout>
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
