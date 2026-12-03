<script lang="ts">
  import { createEventDispatcher, onMount } from 'svelte'
  import { fly } from 'svelte/transition'
  import Konva from 'konva'
  import { aerAns, darkTheme } from '#lib/store.ts'
  export let txtArr: string[]
  export let highlightAns: number | null = null
  export let highlightWrong: number | null = null
  /** Static examples (How To Play) must not react to clicks */
  export let interactive = true

  const dispatch = createEventDispatcher()
  const sceneWidth = 300
  const sceneHeight = 50
  const letterCount = 16
  const correctColor = () => ($darkTheme ? '#99f6e4' : '#115e59')
  const wrongColor = '#d97706'
  const textColor = () => ($darkTheme ? '#fff' : '#000')

  let parent: HTMLDivElement
  let container: HTMLDivElement
  let renderText: ((txtArr: string[]) => void) | undefined
  // Only the first click on each generated row counts
  let answered = false

  onMount(() => {
    const stage = new Konva.Stage({ container, width: sceneWidth, height: sceneHeight })
    const layer = new Konva.Layer({ listening: interactive })
    stage.add(layer)

    const texts: Konva.Text[] = Array.from(
      { length: letterCount },
      () => new Konva.Text({ fontSize: 50, fill: textColor() })
    )
    texts.forEach((text) => layer.add(text))

    renderText = (txtArr: string[]) => {
      answered = false
      let aerPadding = false
      for (let i = 0; i < letterCount; i++) {
        aerPadding = i > 0 && (txtArr[i - 1] === 'แ' || aerPadding)
        texts[i].setAttrs({
          text: txtArr[i],
          x: 15 * i + 22 + (aerPadding ? 14 : 0),
          fill:
            highlightWrong === i ? wrongColor : highlightAns === i ? correctColor() : textColor()
        })
      }
      layer.batchDraw()
    }

    const handleResize = () => {
      const scale = parent.offsetWidth / sceneWidth
      stage.width(sceneWidth * scale)
      stage.height(sceneHeight * scale)
      stage.scale({ x: scale, y: scale })
    }
    window.addEventListener('resize', handleResize)

    // Re-render (keeping highlights) whenever the theme changes
    const unsubscribeTheme = darkTheme.subscribe(() => renderText?.(txtArr))

    layer.on('click tap', (e) => {
      if (!interactive || answered) return
      answered = true
      const picked = texts.indexOf(e.target as Konva.Text)
      if (picked === $aerAns) {
        texts[picked].fill(correctColor())
        dispatch('true')
      } else {
        texts[picked].fill(wrongColor)
        texts[$aerAns].fill(correctColor())
        dispatch('false')
      }
      layer.batchDraw()
      dispatch('answer')
    })

    handleResize()

    return () => {
      window.removeEventListener('resize', handleResize)
      unsubscribeTheme()
      stage.destroy()
    }
  })

  $: renderText?.(txtArr)
</script>

<div in:fly={{ y: -5 }} bind:this={parent} class="w-full flex items-center justify-center">
  <div
    bind:this={container}
    class="border-2 border-teal-800 dark:border-teal-200 rounded-2xl p-2"
  ></div>
</div>
