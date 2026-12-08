# 울진비행장(RKTL) 3 NM AIP 3D 지도

울진비행장(RKTL) 3 NM AIP 3D 복셀 지도의 정적 웹 배포 저장소입니다.

- **접속 주소**: https://minoltianblue-ops.github.io/rktl-3nm-map/
- **원본 저장소**: `minoltianblue-ops/uljin-airport-rktl` (private)
- **배포 기준 커밋**: `9d393ee` (`3nm/dist/RKTL-3NM-AIP.html`)
- **주의**: 시각화 전용이며, 운항·항법·기상 판단용으로 사용할 수 없습니다.

## 업데이트 방법

```sh
cd /Users/jaehunjung/Projects/uljin-airport-rktl/3nm
npm run build -- aip
cp dist/RKTL-3NM-AIP.html /Users/jaehunjung/Projects/rktl-3nm-map/index.html
cd /Users/jaehunjung/Projects/rktl-3nm-map
git add index.html README.md
git commit -m "chore: update RKTL 3NM AIP map"
git push origin main
```
