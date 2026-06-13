<script setup>
import { useForm, Head, Link, usePage } from '@inertiajs/vue3'
import { ref, computed } from 'vue'
import Button from '@/Components/ui/Button.vue'
import Input from '@/Components/ui/Input.vue'
import Card from '@/Components/ui/Card.vue'
import Footer from '@/Components/Footer.vue'
import LanguageToggle from '@/Components/shared/LanguageToggle.vue'
import LoginFaceModal from '@/Components/shared/LoginFaceModal.vue'
import { Lock, User, LogIn, Eye, EyeOff, Mail } from 'lucide-vue-next'
import axios from 'axios'

const page = usePage()
const props = defineProps({
    errors: Object,
    auth: Object,
    ziggy: Object,
    system: Object,
    translations: Object,
})

const ui = computed(() => page.props.translations?.ui || {})

const form = useForm({
    email: '',
    password: '',
    remember: false,
    latitude: null,
    longitude: null,
})

const showPassword = ref(false)
const showFaceModal = ref(false)
const isFaceVerified = ref(false)

const handleInitialLogin = async () => {
    if (form.processing) return
    
    // First, check if user needs face verification
    try {
        form.processing = true
        const res = await axios.post(route('api.login.check-face'), {
            email: form.email
        })
        
        if (res.data.needs_face && !isFaceVerified.value) {
            showFaceModal.value = true
            form.processing = false
            return
        }
        
        // If no face needed or already verified, proceed to location check
        getLocationAndSubmit()
    } catch (err) {
        console.error('Face check failed:', err)
        getLocationAndSubmit() // Fallback to normal login if API fails
    }
}

const onFaceApproved = () => {
    isFaceVerified.value = true
    showFaceModal.value = false
    getLocationAndSubmit()
}

const getLocationAndSubmit = () => {
    form.processing = true
    if (navigator.geolocation) {
        navigator.geolocation.getCurrentPosition(
            (position) => {
                form.latitude = position.coords.latitude
                form.longitude = position.coords.longitude
                // Save to localStorage so future Inertia requests can attach them via Axios headers
                localStorage.setItem('pos_user_lat', form.latitude)
                localStorage.setItem('pos_user_lng', form.longitude)
                submitForm()
            },
            (error) => {
                console.warn('Geolocation error:', error.message)
                submitForm()
            },
            { timeout: 5000, maximumAge: 60000 }
        )
    } else {
        submitForm()
    }
}

const submitForm = () => {
    form.post(route('login'), {
        onFinish: () => form.reset('password'),
    })
}
</script>

<template>
    <div class="min-h-screen flex flex-col items-center justify-center bg-background relative overflow-hidden p-6">
        <Head :title="ui.staff_login || 'Login Staff'" />

        <LoginFaceModal 
            :show="showFaceModal" 
            :email="form.email"
            @close="showFaceModal = false"
            @approved="onFaceApproved"
        />

        <!-- Background Decorations -->
        <div class="absolute top-[-20%] -left-[10%] w-[60%] h-[60%] bg-primary/5 rounded-full blur-[120px] pointer-events-none animate-pulse"></div>
        <div class="absolute bottom-[-20%] -right-[10%] w-[50%] h-[50%] bg-accent/10 rounded-full blur-[100px] pointer-events-none animate-pulse" style="animation-delay: 2s"></div>
        <div class="absolute inset-0 bg-[url('https://www.transparenttextures.com/patterns/cubes.png')] opacity-[0.03] pointer-events-none"></div>

        <!-- Language Toggle -->
        <div class="fixed top-8 right-8 z-50">
            <LanguageToggle />
        </div>

        <!-- Central Container -->
        <div class="w-full max-w-[440px] relative z-10 flex flex-col items-center">
            <!-- Logo & Brand Section -->
            <div class="text-center space-y-4 mb-10">
                <div class="inline-flex items-center justify-center w-24 h-24 rounded-[2rem] bg-white border border-secondary shadow-2xl shadow-primary/5 p-4 transform hover:scale-105 transition-transform duration-500">
                    <img 
                        v-if="$page.props.system?.logo" 
                        :src="$page.props.system.logo" 
                        :alt="$page.props.system.name"
                        class="w-full h-full object-contain"
                    />
                    <LogIn v-else class="w-12 h-12 text-primary" />
                </div>
                <div class="space-y-1">
                    <h1 class="text-4xl font-black tracking-tighter text-primary uppercase leading-none">
                        {{ $page.props.system.name }}
                    </h1>
                    <p class="text-[10px] font-black text-muted-foreground/60 uppercase tracking-[0.4em] ml-1">
                        {{ ui.staff_access_portal || 'Staff Access Portal' }}
                    </p>
                </div>
            </div>

            <!-- Login Form Area -->
            <div class="w-full space-y-8">
                <div class="text-center space-y-2">
                    <h2 class="text-3xl font-black tracking-tight text-foreground">{{ ui.welcome_back || 'Welcome Back' }}</h2>
                    <p class="text-sm font-medium text-muted-foreground">{{ ui.enter_details || 'Please enter your account details' }}</p>
                </div>

                <form @submit.prevent="handleInitialLogin" class="space-y-5">
                    <div class="space-y-2">
                        <label class="text-[10px] font-bold uppercase tracking-[0.2em] text-muted-foreground/80 ml-1">
                            {{ ui.email_address || 'Email Address' }}
                        </label>
                        <div class="relative group">
                            <div class="absolute left-4 top-1/2 -translate-y-1/2 text-muted-foreground group-focus-within:text-primary transition-colors">
                                <User class="w-5 h-5" />
                            </div>
                            <Input 
                                v-model="form.email" 
                                type="email" 
                                placeholder="staff@example.com"
                                class="h-14 pl-12 bg-white border-secondary focus:ring-primary/20 transition-all text-base rounded-2xl shadow-sm"
                                required
                                autocomplete="username"
                            />
                        </div>
                        <div v-if="form.errors.email" class="text-xs text-destructive mt-1 font-semibold">{{ form.errors.email }}</div>
                    </div>

                    <div class="space-y-2">
                        <label class="text-[10px] font-bold uppercase tracking-[0.2em] text-muted-foreground/80 ml-1">
                            {{ ui.password || 'Password' }}
                        </label>
                        <div class="relative group">
                            <div class="absolute left-4 top-1/2 -translate-y-1/2 text-muted-foreground group-focus-within:text-primary transition-colors">
                                <Lock class="w-5 h-5" />
                            </div>
                            <Input 
                                v-model="form.password" 
                                :type="showPassword ? 'text' : 'password'" 
                                placeholder="••••••••"
                                class="h-14 pl-12 pr-12 bg-white border-secondary focus:ring-primary/20 transition-all text-base rounded-2xl shadow-sm"
                                required
                                autocomplete="current-password"
                            />
                            <button 
                                type="button"
                                @click="showPassword = !showPassword"
                                class="absolute right-4 top-1/2 -translate-y-1/2 p-1 text-muted-foreground hover:text-primary transition-colors"
                            >
                                <Eye v-if="!showPassword" class="w-5 h-5" />
                                <EyeOff v-else class="w-5 h-5" />
                            </button>
                        </div>
                        <div v-if="form.errors.password" class="text-xs text-destructive mt-1 font-semibold">{{ form.errors.password }}</div>
                    </div>

                    <div class="flex items-center justify-between px-1">
                        <label class="flex items-center gap-2.5 cursor-pointer group">
                            <input 
                                type="checkbox" 
                                v-model="form.remember"
                                class="rounded-lg border-secondary text-primary focus:ring-primary/30 h-5 w-5 transition-all cursor-pointer"
                            />
                            <span class="text-xs font-bold text-muted-foreground group-hover:text-primary transition-colors uppercase tracking-widest">{{ ui.remember_me || 'Remember Me' }}</span>
                        </label>

                        <Link 
                            :href="route('password.request')"
                            class="text-xs font-bold text-primary hover:underline transition-all uppercase tracking-widest"
                        >
                            {{ ui.forgot_password || 'Forgot?' }}
                        </Link>
                    </div>

                    <Button 
                        type="submit" 
                        class="w-full h-14 text-sm font-black uppercase tracking-[0.2em] rounded-2xl shadow-xl shadow-primary/20 transition-all hover:translate-y-[-2px] hover:shadow-2xl hover:shadow-primary/30 active:translate-y-0"
                        :disabled="form.processing"
                    >
                        <span v-if="form.processing" class="flex items-center gap-2">
                            <svg class="animate-spin h-5 w-5" viewBox="0 0 24 24">
                                <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4" fill="none"></circle>
                                <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                            </svg>
                            {{ ui.processing || 'Processing...' }}
                        </span>
                        <span v-else class="flex items-center gap-2">
                            {{ ui.sign_in_now || 'Sign In' }}
                            <LogIn class="w-5 h-5" />
                        </span>
                    </Button>
                </form>

                <!-- Social & Other Methods -->
                <div class="space-y-6">
                    <div class="relative">
                        <div class="absolute inset-0 flex items-center">
                            <span class="w-full border-t border-secondary"></span>
                        </div>
                        <div class="relative flex justify-center text-[10px] uppercase font-black tracking-[0.3em]">
                            <span class="bg-background px-6 text-muted-foreground/40">{{ ui.or_continue_with || 'Other Access' }}</span>
                        </div>
                    </div>

                    <div class="grid grid-cols-2 gap-4">
                        <a 
                            :href="route('login.google')"
                            class="flex items-center justify-center gap-3 h-14 bg-white border border-secondary rounded-2xl hover:border-primary/30 hover:bg-primary/5 transition-all group"
                        >
                            <svg class="w-5 h-5 group-hover:scale-110 transition-transform" viewBox="0 0 24 24">
                                <path d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.18 1-.78 1.85-1.63 2.51v2.08h2.64c1.55-1.42 2.43-3.52 2.43-5.6z" fill="#4285F4"/>
                                <path d="M12 23c2.97 0 5.46-.98 7.28-2.66l-2.64-2.08c-.5.33-1.14.53-2.14.53-1.85 0-3.41-1.25-3.97-2.93H7.82v2.1C8.96 20.48 10.37 23 12 23z" fill="#34A853"/>
                                <path d="M8.03 15.86c-.14-.42-.22-.87-.22-1.34s.08-.92.22-1.34V11.1H7.82C7.31 12.1 7 13.5 7 14.5s.31 2.4.82 3.4l.21-1.04z" fill="#FBBC05"/>
                                <path d="M12 5.07c1.62 0 3.07.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 10.37 1 8.96 3.52 7.82 5.58l2.53 1.96c.56-1.68 2.12-2.93 3.97-2.93z" fill="#EA4335"/>
                            </svg>
                            <span class="text-[10px] font-black uppercase tracking-widest text-primary">Google</span>
                        </a>
                        
                        <Link 
                            :href="route('otp.login')" 
                            class="flex items-center justify-center gap-3 h-14 bg-white border border-secondary rounded-2xl hover:border-primary/30 hover:bg-primary/5 transition-all group"
                        >
                            <div class="p-1.5 rounded-lg bg-primary/10 text-primary group-hover:bg-primary group-hover:text-white transition-all">
                                <Mail class="w-4 h-4" />
                            </div>
                            <span class="text-[10px] font-black uppercase tracking-widest text-primary">OTP Email</span>
                        </Link>
                    </div>
                </div>
            </div>

            <Footer class="mt-16 !bg-transparent !p-0 opacity-60 hover:opacity-100 transition-opacity" />
        </div>
    </div>
</template>
