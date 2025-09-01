# mergred_playlist.m3u
# scripts/fusion_m3u.py
import os

def read_m3u(path):
    with open(path, 'r', encoding='utf-8') as f:
        return [line.rstrip('\n') for line in f]

def merge_m3u(paths):
    seen = set()
    merged = []
    header_seen = False
    for path in paths:
        lines = read_m3u(path)
        for line in lines:
            if line.startswith('#EXTINF:') or line.startswith('#EXTM3U'):
                merged.append(line)
                header_seen = True
            elif line.strip() == '' or line.startswith('#'):
                # Conserver #EXTM3U unique si présent, ignorer les autres commentaires/vides
                if line.startswith('#EXTM3U') and '#EXTM3U' not in merged:
                    merged.append(line)
            else:
                if line not in seen:
                    merged.append(line)
                    seen.add(line)
    # Si aucun header #EXTM3U n'a été ajouté, ajouter manuellement
    if not any(l.startswith('#EXTM3U') for l in merged):
        merged.insert(0, '#EXTM3U')
    return merged

def save_m3u(lines, output_path):
    os.makedirs(os.path.dirname(output_path), exist_ok=True)
    with open(output_path, 'w', encoding='utf-8') as f:
        for line in lines:
            f.write(line + '\n')

if __name__ == '__main__':
    paths = ['data/index.country.m3u', 'data/index.language.m3u']
    merged_lines = merge_m3u(paths)
    save_m3u(merged_lines, 'merged/merged_playlist.m3u')
    print('Fusion terminée: merged/merged_playlist.m3u')
```
