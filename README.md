import React, { useEffect, useRef, useState } from "react";
// AppleMusic-style Lyrics Screen (single-file React component)
// Tailwind CSS utility classes are used for styling (no extra imports needed)
// Default export: LyricsScreen
// Usage example:
// <LyricsScreen
//   track={{ title: "Song Title", artist: "Artist Name", albumArt: "/path/to/art.jpg", duration: 240 }}
//   lyrics={[ {time:0, text:"Intro..."}, {time:10, text:"First line"}, ... ]}
// />

export default function LyricsScreen({
  track = {
    title: "Sample Song",
    artist: "Sample Artist",
    albumArt:
      "https://images.unsplash.com/photo-1511671782779-c97d3d27a1d4?auto=format&fit=crop&w=1200&q=80",
    duration: 210,
  },
  lyrics = [
    { time: 0, text: "(Instrumental intro)" },
    { time: 8, text: "When the night has come" },
    { time: 12, text: "And the land is dark" },
    { time: 18, text: "And the moon is the only light we'll see" },
    { time: 26, text: "No, I won't be afraid" },
    { time: 30, text: "Oh, I won't be afraid" },
    { time: 35, text: "Just as long as you stand, stand by me" },
    { time: 45, text: "So darlin', darlin', stand by me" },
    { time: 60, text: "Oh, stand by me" },
    { time: 80, text: "Stand by me" },
    { time: 110, text: "(Repeat chorus)" },
  ],
}) {
  const [playing, setPlaying] = useState(false);
  const [time, setTime] = useState(0);
  const intervalRef = useRef(null);
  const containerRef = useRef(null);
  const lineRefs = useRef([]);

  // Determine current lyric index from time
  const currentIndex = (() => {
    for (let i = lyrics.length - 1; i >= 0; i--) {
      if (time >= lyrics[i].time) return i;
    }
    return 0;
  })();

  // Auto-advance simulated playback
  useEffect(() => {
    if (playing) {
      intervalRef.current = setInterval(() => {
        setTime((t) => {
          if (t >= track.duration) {
            clearInterval(intervalRef.current);
            setPlaying(false);
            return track.duration;
          }
          return +(t + 0.5).toFixed(2);
        });
      }, 500);
    }
    return () => clearInterval(intervalRef.current);
  }, [playing, track.duration]);

  // When the currentIndex changes, scroll it into center of the lyrics container
  useEffect(() => {
    const el = lineRefs.current[currentIndex];
    const container = containerRef.current;
    if (el && container) {
      const elOffset = el.offsetTop;
      const elHeight = el.offsetHeight;
      const containerHeight = container.clientHeight;
      const targetScroll = elOffset - containerHeight / 2 + elHeight / 2;
      // Smooth scroll
      container.scrollTo({ top: targetScroll, behavior: "smooth" });
    }
  }, [currentIndex]);

  // Helpers
  const formatTime = (s) => {
    const mm = Math.floor(s / 60)
      .toString()
      .padStart(2, "0");
    const ss = Math.floor(s % 60)
      .toString()
      .padStart(2, "0");
    return `${mm}:${ss}`;
  };

  const onSeek = (e) => {
    const val = Number(e.target.value);
    setTime(val);
  };

  const togglePlay = () => setPlaying((p) => !p);

  // Render
  return (
    <div className="min-h-screen relative bg-black text-white overflow-hidden">
      {/* Background album art blurred */}
      <div
        className="absolute inset-0 bg-cover bg-center filter blur-3xl scale-110"
        style={{ backgroundImage: `url('${track.albumArt}')`, opacity: 0.4 }}
        aria-hidden
      />

      {/* Gradient overlay */}
      <div className="absolute inset-0 bg-gradient-to-b from-transparent via-black/40 to-black" />

      <div className="relative z-10 max-w-3xl mx-auto px-4 pt-10 pb-12">
        {/* Top area with small controls and track info */}
        <div className="flex items-center gap-4">
          <button
            className="p-2 rounded-full bg-black/40 backdrop-blur-md hover:bg-white/10"
            aria-label="Back"
            onClick={() => window.history.back()}
          >
            ←
          </button>

          <div className="flex-1">
            <div className="text-sm text-gray-300">Now Playing</div>
            <div className="text-lg font-semibold truncate">{track.title}</div>
            <div className="text-sm text-gray-400 truncate">{track.artist}</div>
          </div>

          <div className="w-20 h-20 rounded-xl overflow-hidden shadow-2xl">
            <img src={track.albumArt} alt={`${track.title} cover`} className="w-full h-full object-cover" />
          </div>
        </div>

        {/* Center area: lyrics container */}
        <div className="mt-8 grid grid-cols-1 md:grid-cols-[1fr,300px] gap-6 items-start">
          {/* Lyrics column */}
          <div className="bg-black/30 rounded-2xl p-6 backdrop-blur-md border border-white/6">
            <div className="h-96 overflow-hidden">
              {/* Lyrics scroller */}
              <div ref={containerRef} className="h-full overflow-y-auto py-6">
                <div className="flex flex-col gap-4 px-2">
                  {lyrics.map((line, i) => (
                    <div
                      key={i}
                      ref={(el) => (lineRefs.current[i] = el)}
                      className={`transition-all duration-300 ease-in-out transform origin-left px-2 py-1 rounded-md leading-7 text-center ${
                        i === currentIndex
                          ? "scale-105 text-white font-semibold text-lg"
                          : "text-gray-300 text-base opacity-80"
                      }`}
                    >
                      {line.text}
                    </div>
                  ))}
                </div>
              </div>
            </div>

            {/* Scrubbing / progress */}
            <div className="mt-4">
              <input
                type="range"
                min={0}
                max={track.duration}
                value={time}
                step={0.01}
                onChange={onSeek}
                className="w-full h-1 appearance-none bg-white/20 rounded-full"
              />
              <div className="flex justify-between text-xs text-gray-400 mt-2">
                <div>{formatTime(time)}</div>
                <div>{formatTime(track.duration)}</div>
              </div>

              <div className="flex items-center justify-center gap-6 mt-4">
                <button
                  className="p-3 rounded-full bg-white/6 hover:bg-white/10"
                  onClick={() => setTime(Math.max(0, time - 10))}
                  aria-label="Rewind 10s"
                >
                  ⏪
                </button>
                <button
                  className="p-4 rounded-full bg-white text-black font-bold shadow-lg"
                  onClick={togglePlay}
                  aria-label={playing ? "Pause" : "Play"}
                >
                  {playing ? "❚❚" : "▶"}
                </button>
                <button
                  className="p-3 rounded-full bg-white/6 hover:bg-white/10"
                  onClick={() => setTime(Math.min(track.duration, time + 10))}
                  aria-label="Forward 10s"
                >
                  ⏩
                </button>
              </div>
            </div>
          </div>

          {/* Right column: Larger album art + metadata (like Apple Music's floating panel) */}
          <div className="hidden md:block">
            <div className="sticky top-20">
              <div className="rounded-3xl overflow-hidden shadow-2xl border border-white/6">
                <img src={track.albumArt} alt="Album art" className="w-full h-80 object-cover" />
                <div className="p-4 bg-gradient-to-t from-black/30 to-transparent">
                  <div className="text-lg font-semibold">{track.title}</div>
                  <div className="text-sm text-gray-300">{track.artist}</div>
                  <div className="mt-3 text-sm text-gray-400">Album • 2025</div>
                </div>
              </div>

              {/* small helpful tips like Karaoke view or Follow lyrics */}
              <div className="mt-4 grid grid-cols-2 gap-3">
                <button className="py-2 px-3 rounded-lg bg-white/6 hover:bg-white/10">Karaoke View</button>
                <button className="py-2 px-3 rounded-lg bg-white/6 hover:bg-white/10">Save</button>
              </div>
            </div>
          </div>
        </div>

        {/* Footer note */}
        <div className="mt-8 text-center text-sm text-gray-500">Lyrics shown in sync — built like Apple Music's style.</div>
      </div>
    </div>
  );
}
