<script lang="ts">
    import UiBrowser from "./UiBrowser.svelte";

    /* wallpaper image & license sources:
    Valley by Claudel Rheault   https://unsplash.com/photos/mountain-covered-with-green-grass-ZVbv1akA-l4
    Jahra by Di7ane             https://commons.wikimedia.org/wiki/File:Jahra_Nature_Reserve_in_Kuwait_-_Aerial_photography.jpg
    Flowers by Wouter Hagens    https://commons.wikimedia.org/wiki/File:Close-up_van_bloemstuk.jpg
    */
    const wallpapers = 
    Object.values(
        import.meta.glob('$lib/images/wallpapers/*', { eager: true })
    ).map<string>(
        (mod: any) => `url(${mod.default})`
    );
        
    let wallpaperIndex: number = $state(1);

    function cycleWallpaper() {
        wallpaperIndex = (wallpaperIndex + 1) % (wallpapers.length + 1);
    }
</script>



<div class="UiDesktop">
    <button class="wallpaper" aria-label="wallpaper" 
    onclick={cycleWallpaper}
    style:background-image={wallpaperIndex < wallpapers.length ? wallpapers[wallpaperIndex] : 'none'} 
    >
    </button>

    <div class="frameBrowser">
        <UiBrowser/>
    </div>
</div>



<style>
    .UiDesktop {
        position: relative;
        overflow: hidden;
        width: 100%;
        height: 100%;
        background: linear-gradient(in oklab calc(atan2(100dvh, 100dvw / 3)), #c63d31 25%, #ffffff 25% 50%, #2e2e2e 50% 75%, #ffc900 75%);
    }

    .wallpaper {
        position: relative;
        position: fixed;
        width: 100%;
        height: 100%;
        border: none;
        border-radius: unset;
        background-color: transparent;
        background-repeat: no-repeat;
        background-size: cover;
    }

    .frameBrowser {
        position: relative;
        width: calc(100% - 10dvw);
        height: calc(100% - 10dvh);
        margin: 5dvh 5dvw;
    }
</style>