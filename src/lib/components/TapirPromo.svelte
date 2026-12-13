<script lang="ts">
    import { page } from '$app/stores';
    import { t } from '$lib/i18n/config';

    let dict = $derived($page.data.dict);

    const utm = 'utm_source=uploadless.app&utm_medium=sidebar&utm_campaign=cross_promo';
    const items = [
        { key: 'video', icon: 'video', href: `https://tapirupscale.com/?${utm}&utm_content=video_upscaler` },
        { key: 'image', icon: 'photo', href: `https://tapirupscale.com/image-upscaler?${utm}&utm_content=image_upscaler` }
    ];
</script>

<div class="card tapir-promo">
    <p class="sb-title">{t('promo.tapir.card.title', dict)}</p>
    <div class="rel-list">
        {#each items as item}
            <a href={item.href} class="rel-item" target="_blank" rel="noopener">
                <i class="ti ti-{item.icon}" aria-hidden="true"></i>
                <div>
                    <span class="rel-name">{t(`promo.tapir.card.${item.key}.name`, dict)}</span>
                    <span class="rel-sub">{t(`promo.tapir.card.${item.key}.desc`, dict)}</span>
                </div>
            </a>
        {/each}
    </div>
    <p class="ai-tip">{t('promo.tapir.card.ai_tip', dict)}</p>
</div>

<style>
    .tapir-promo {
        margin-top: 14px;
        background: linear-gradient(160deg, #eef6ff, #f2f0ff);
    }
    /* The card keeps its light background in every theme, so pin the text colors. */
    .tapir-promo :is(.sb-title, .rel-sub, i) { color: #56627a; }
    .ai-tip {
        margin: 0;
        padding: 9px 14px 11px;
        border-top: 1px solid var(--bd-lt);
        font-size: 13px;
        line-height: 1.4;
        color: #28344a;
    }
    .tapir-promo .rel-name { color: #28344a; }
    .tapir-promo .rel-item:hover { background: rgba(255, 255, 255, 0.7); }
    .tapir-promo .rel-item:hover .rel-name { color: #315fc4; }
</style>
