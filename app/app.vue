<script setup lang="ts">
import { Magic } from "magic-sdk";
import {
    http,
    createWalletClient,
    createPublicClient,
    custom,
    formatEther,
    parseEther,
} from "viem";
import { celoSepolia } from "viem/chains";

const publicKey = "";
const alchemyKey = "";

const magic = new Magic(publicKey, {
    network: {
        chainId: celoSepolia.id,
        rpcUrl: `https://celo-sepolia.g.alchemy.com/v2/${alchemyKey}`,
    },
});

const publicClient = createPublicClient({
    chain: celoSepolia,
    transport: http(`https://celo-sepolia.g.alchemy.com/v2/${alchemyKey}`),
});

const rpcInterceptor = new Proxy(magic.rpcProvider, {
    get(target, prop, receiver) {
        if (prop === "request") {
            return (args: { method: string; params?: any[] }) => {
                console.log("[magic rpc]", args.method, args.params);
                return target.request(args);
            };
        }
        return Reflect.get(target, prop, receiver);
    },
});

const walletClient = createWalletClient({
    chain: celoSepolia,
    transport: custom(rpcInterceptor),
});

const email = ref("");
const user = ref<any>(null);
const address = ref<`0x${string}`>();
const balance = ref("");
const loading = ref(false);

onMounted(async () => {
    if (await magic.user.isLoggedIn()) {
        user.value = await magic.user.getInfo();
        await loadWallet();
    }
});

async function login() {
    loading.value = true;
    try {
        await magic.auth.loginWithEmailOTP({ email: email.value });
        user.value = await magic.user.getInfo();
        await loadWallet();
    } finally {
        loading.value = false;
    }
}

async function logout() {
    await magic.user.logout();
    user.value = null;
    address.value = undefined;
    balance.value = "";
}

async function loadWallet() {
    const [addr] = await walletClient.getAddresses();
    address.value = addr;
    if (addr) {
        const bal = await publicClient.getBalance({ address: addr });
        balance.value = formatEther(bal);
    }
}

async function sendTransaction() {
    if (address.value) {
        const hash = await walletClient.sendTransaction({
            account: address.value,
            to: "0x0188CeE01089eE02EB90D7f7f11b7abbcf39A185",
            value: parseEther("0.1"),
        });
        console.log("tx hash:", hash);
        await publicClient.waitForTransactionReceipt({ hash });
        await loadWallet();
    }
}
</script>

<template>
    <div v-if="!user">
        <h1>Login</h1>
        <input v-model="email" type="email" placeholder="Enter your email" />
        <button @click="login" :disabled="loading">
            {{ loading ? "Sending..." : "Login" }}
        </button>
    </div>

    <div v-else>
        <h1>Welcome {{ user.email }}</h1>
        <p>Address: {{ address }}</p>
        <p>Balance: {{ balance }} CELO (Sepolia)</p>
        <button @click="sendTransaction">Send 0.001</button>
        <button @click="logout">Logout</button>
    </div>
</template>
