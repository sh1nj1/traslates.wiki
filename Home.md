Welcome to the traslates wiki!

# Tips

To strip english subtitles in English and Korean mixtures.

`perl -ne 'print unless /^[a-zA-Z -\.?!&@''",]+$/' coherence-en-ko.srt > coherence-ko.srt`

