<template>
  <div
    v-show="visible"
    class="flex w-full flex-col items-center px-2"
    :style="{ '--pet-ui-scale': scale }"
  >
    <!-- 对话/输入共用容器：说话态上栏角色铭牌+下栏台词，输入态上栏 USER+下栏输入。
         背景浅蓝重毛玻璃、边缘羽化，无硬边框；最小高度为头像圆框的一半 -->
    <div
      class="relative flex w-full flex-col overflow-hidden"
      :class="[speaking ? 'cursor-pointer' : '', animClass]"
      :style="{ minHeight: px(BOX_MIN_H), borderRadius: px(14) }"
      @click="speaking && emit('advance')"
    >
      <div class="pet-chat-bg absolute inset-0" :style="{ borderRadius: px(14) }"></div>

      <div class="relative flex flex-1 flex-col">
        <!-- 上栏：名字 | 称号 | 情绪（说话） / USER | 玩家名（输入），细实线分隔 -->
        <div
          class="flex items-center gap-[calc(6px*var(--pet-ui-scale,1))] px-[calc(12px*var(--pet-ui-scale,1))] pt-[calc(7px*var(--pet-ui-scale,1))] pb-[calc(5px*var(--pet-ui-scale,1))]"
        >
          <template v-if="speaking">
            <span
              class="truncate text-[calc(13px*var(--pet-ui-scale,1))] font-bold text-white [text-shadow:0_1px_4px_rgba(0,0,0,0.5)]"
              >{{ title }}</span
            >
            <span v-if="subtitle" class="h-[0.9em] w-px shrink-0 bg-white/20"></span>
            <span
              v-if="subtitle"
              class="truncate text-[calc(11px*var(--pet-ui-scale,1))] font-bold text-[#6eb4ff] [text-shadow:0_1px_4px_rgba(0,0,0,0.5)]"
              >{{ subtitle }}</span
            >
            <span v-if="emotion" class="h-[0.9em] w-px shrink-0 bg-white/20"></span>
            <span
              v-if="emotion"
              class="truncate text-[calc(11px*var(--pet-ui-scale,1))] font-bold text-[#ff77dd] [text-shadow:0_1px_4px_rgba(0,0,0,0.5)]"
              >{{ emotion }}</span
            >
          </template>
          <template v-else>
            <span
              class="text-[calc(12px*var(--pet-ui-scale,1))] font-bold text-white [text-shadow:0_1px_4px_rgba(0,0,0,0.5)]"
              >USER</span
            >
            <span v-if="playerName" class="h-[0.9em] w-px shrink-0 bg-white/20"></span>
            <span
              v-if="playerName"
              class="truncate text-[calc(11px*var(--pet-ui-scale,1))] font-bold text-[#6eb4ff] [text-shadow:0_1px_4px_rgba(0,0,0,0.5)]"
              >{{ playerName }}</span
            >
          </template>
        </div>
        <div class="mx-[calc(10px*var(--pet-ui-scale,1))] h-px shrink-0 bg-white/15"></div>

        <!-- 下栏：台词打字机 / 输入框，发送键钉右下角（说话时隐藏） -->
        <div
          class="relative flex-1 px-[calc(12px*var(--pet-ui-scale,1))] pt-[calc(6px*var(--pet-ui-scale,1))] pb-[calc(8px*var(--pet-ui-scale,1))]"
        >
          <div
            v-show="speaking"
            ref="textRef"
            class="dialog-text-lock pet-dialog-scroll overflow-y-auto text-[calc(15px*var(--pet-ui-scale,1))] leading-snug font-bold break-all whitespace-pre-line text-white [text-shadow:0_0_3px_rgba(0,0,0,0.9),0_1px_4px_rgba(0,0,0,0.5)]"
            :style="{ maxHeight: `${maxHeight}px` }"
          ></div>
          <textarea
            v-show="!speaking"
            ref="textareaRef"
            v-model="messageText"
            rows="1"
            :placeholder="placeholderText"
            :readonly="!isInputEnabled"
            class="w-full resize-none border-none bg-transparent pr-[calc(30px*var(--pet-ui-scale,1))] leading-snug font-bold text-white outline-none placeholder:text-white/50 placeholder:shadow-none [&::-webkit-scrollbar]:hidden"
            :style="{ fontSize: 'calc(15px * var(--pet-ui-scale, 1))', maxHeight: '3.9em' }"
            @keydown.enter.exact.prevent="send"
            @compositionstart="isComposing = true"
            @compositionend="isComposing = false"
          ></textarea>
          <button
            v-if="!speaking"
            type="button"
            class="absolute right-[calc(8px*var(--pet-ui-scale,1))] bottom-[calc(6px*var(--pet-ui-scale,1))] flex size-[calc(28px*var(--pet-ui-scale,1))] cursor-pointer items-center justify-center rounded-full border-0 bg-transparent text-white/85 transition-colors hover:bg-white/10 disabled:cursor-default disabled:opacity-35"
            :title="isSending ? t('game.dialog.stop') : undefined"
            :disabled="!isInputEnabled && !isSending"
            @click.stop="isSending ? stop() : send()"
          >
            <Square v-if="isSending" :size="13" fill="currentColor" />
            <SendHorizontal v-else :size="16" />
          </button>
        </div>
      </div>
    </div>

    <div class="mt-1 w-full" :style="{ maxHeight: 'var(--notify-h)' }">
      <PetNotification />
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, nextTick, ref, watch } from "vue";
import { useI18n } from "vue-i18n";
import { getCurrentWindow } from "@tauri-apps/api/window";
import { PET_SEND_EVENT } from "@/components/pet/petMirror";
import { useGameStore } from "@/stores/modules/game";
import { useSettingsStore } from "@/stores/modules/settings";
import { useChatInput } from "@/composables/chat/useChatInput";
import { useDialogStatus } from "@/composables/chat/useDialogStatus";
import { useTypeWriter } from "@/composables/ui/useTypeWriter";
import { createCharRevealWriter } from "@/utils/typewriter/charReveal";
import { charRevealCharHtml } from "@/utils/typewriter/charHtml";
import { AVATAR_BAND_BASE } from "./constants";
import PetNotification from "./PetNotification.vue";
import { SendHorizontal, Square } from "@lucide/vue";

const props = defineProps<{
  visible: boolean;
  speaking: boolean;
  line: string;
  /** 台词序号，由主窗口随镜像发下；drained 时原样回传，用于区分是哪一句 */
  lineId: number;
  title?: string;
  subtitle?: string;
  emotion?: string;
  speed?: number;
  instant?: boolean;
  maxHeight: number;
}>();

const emit = defineEmits<{ advance: []; drained: [lineId: number] }>();

const { t } = useI18n();
const gameStore = useGameStore();
const settingsStore = useSettingsStore();

const scale = computed(() => settingsStore.pet?.scale || 1);
const px = (base: number) => `${Math.round(base * scale.value)}px`;
// 手稿：容器最小高度为头像圆框的一半
const BOX_MIN_H = AVATAR_BAND_BASE / 2;

const playerName = computed(() => gameStore.userName);

const animClass = computed(() => (props.visible ? "dialog-enter" : ""));

// --- 输入接线：与主界面 GameDialog 共用同一实现，发送桥接回主窗口 ---
const {
  text: messageText,
  isComposing,
  isSending,
  send,
  stop,
} = useChatInput({
  noModelTitleKey: "views.pet.chatInput.noModelTitle",
  noModelMessageKey: "views.pet.chatInput.noModelMessage",
  remoteSend: (text, screenshotBase64) => {
    void getCurrentWindow().emitTo("main", PET_SEND_EVENT, { text, screenshotBase64 });
  },
});

const { placeholderState, isInputEnabled } = useDialogStatus();

const placeholderText = computed(() => {
  const s = placeholderState.value;
  switch (s.kind) {
    case "hint":
      return s.hint || t("views.pet.chatInput.placeholder");
    case "thinking":
      return s.length > 0
        ? t("views.pet.chatInput.deepThought", { message: s.message, length: s.length })
        : s.message;
    case "waiting":
      return t("views.pet.chatInput.waiting");
    case "responding":
      return t("views.pet.chatInput.chatting");
    case "presenting":
      return "";
    default:
      return t("views.pet.chatInput.placeholderDefault");
  }
});

const textareaRef = ref<HTMLTextAreaElement | null>(null);

// 自动增高：隐藏时 scrollHeight 为 0，量了会把 textarea 钉成 0 高，
// 所以只在可见时测量，且每次从隐藏切回可见补量一次
const grow = () => {
  const el = textareaRef.value;
  if (!el || el.offsetParent === null) return;
  el.style.height = "auto";
  el.style.height = `${el.scrollHeight}px`;
};

watch([messageText, scale, () => props.speaking, () => props.visible], () => nextTick(grow), {
  flush: "post",
});

// --- 台词打字机 ---
const textRef = ref<HTMLElement | null>(null);

const charReveal = createCharRevealWriter({ charHtml: charRevealCharHtml });

const { startTyping, stopTyping, finishTyping, isTyping } = useTypeWriter(
  textRef,
  undefined,
  charReveal.writeFn,
);

const displayEmpty = ref(true);
const shownLine = ref<string | null>(null);

let renderToken = 0;

const applyTextHeight = (line: string) => {
  const el = textRef.value;
  if (!el) return;
  if (!line.trim()) {
    el.style.height = "0px";
    return;
  }
  const clone = el.cloneNode(false) as HTMLDivElement;
  clone.style.cssText = `position:fixed;left:-9999px;top:0;visibility:hidden;height:auto;overflow:visible;width:${el.clientWidth}px`;
  el.parentElement?.appendChild(clone);
  charReveal.renderInstant(clone, line);
  const measured = clone.offsetHeight;
  clone.remove();
  charReveal.reset();
  el.style.height = `${Math.min(measured, props.maxHeight)}px`;
};

const clearDisplay = () => {
  stopTyping();
  if (textRef.value) {
    textRef.value.innerHTML = "";
    textRef.value.style.height = "0px";
  }
  charReveal.reset();
  displayEmpty.value = true;
  shownLine.value = null;
};

const render = async (line: string, instant: boolean) => {
  const token = ++renderToken;
  // 和 token 一起捕获：完成信号必须属于本次渲染的那一句，emit 时再读 props.lineId 会串号
  const id = props.lineId;

  stopTyping();
  if (textRef.value) {
    textRef.value.innerHTML = "";
    textRef.value.style.height = "0px";
    void textRef.value.offsetHeight;
  }
  charReveal.reset();
  applyTextHeight(line);

  if (instant) {
    if (textRef.value) charReveal.renderInstant(textRef.value, line);
    displayEmpty.value = false;
    shownLine.value = line;
    emit("drained", id);
    return;
  }

  await startTyping(line, props.speed);
  if (token !== renderToken) return;
  displayEmpty.value = false;
  shownLine.value = line;
  // 自然打完或被 finishTyping 补全（TypeWriter.finish 会收口 start 的 promise）；过期渲染已被 token 挡掉
  if (!isTyping.value) emit("drained", id);
};

watch(
  () => [props.speaking, props.line, props.instant] as const,
  ([speaking, line, instant], prev) => {
    // 台词清空才丢弃显示内容；drained 只代表「这一句完整显示过」，
    // 切去输入态不是结束，更不能上报——否则会被当成能推进的信号
    if (!line) {
      renderToken++;
      clearDisplay();
      return;
    }
    if (!speaking) return;

    const sameLine = shownLine.value === line;
    const stillShown = prev?.[0] === true && !displayEmpty.value;
    if (stillShown && sameLine) return;

    const restoring = prev?.[0] === false && sameLine;
    void render(line, instant || restoring);
  },
  { immediate: true, flush: "post" },
);

const focusInput = () => {
  void nextTick(() => textareaRef.value?.focus());
};

defineExpose({ isTyping, finishTyping, focusInput });
</script>

<style scoped>
/* 浅蓝 + 重毛玻璃；双向渐变遮罩把玻璃边缘羽化，代替硬边框 */
.pet-chat-bg {
  background: rgba(56, 152, 248, 0.12);
  backdrop-filter: blur(28px) saturate(1.5);
  -webkit-mask-image:
    linear-gradient(to right, transparent 0, #000 12px, #000 calc(100% - 12px), transparent 100%),
    linear-gradient(to bottom, transparent 0, #000 10px, #000 calc(100% - 10px), transparent 100%);
  mask-image:
    linear-gradient(to right, transparent 0, #000 12px, #000 calc(100% - 12px), transparent 100%),
    linear-gradient(to bottom, transparent 0, #000 10px, #000 calc(100% - 10px), transparent 100%);
  -webkit-mask-composite: destination-in;
  mask-composite: intersect;
}

.dialog-enter {
  animation: dialog-in 300ms cubic-bezier(0, 0, 0.2, 1);
}

@keyframes dialog-in {
  from {
    opacity: 0;
    transform: translateY(6px) scale(0.98);
  }
  to {
    opacity: 1;
    transform: none;
  }
}

/* 超长台词右侧细滚动条 */
.pet-dialog-scroll {
  scrollbar-width: thin;
  scrollbar-color: rgba(56, 189, 248, 0.4) transparent;
}
.pet-dialog-scroll::-webkit-scrollbar {
  width: 4px;
}
.pet-dialog-scroll::-webkit-scrollbar-thumb {
  border-radius: 999px;
  background: rgba(56, 189, 248, 0.4);
}
.pet-dialog-scroll::-webkit-scrollbar-track {
  background: transparent;
}

.dialog-text-lock {
  transition: height 0.25s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
</style>
