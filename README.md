# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_21:02:46-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,254 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **11** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 21:02:46 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:02:33 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.067 |  |
| 2026-12-27 21:02:25 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-27 21:01:52 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:01:22 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | -0.131 |  |
| 2026-12-27 21:01:10 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.232 | 🔺 Rising |
| 2026-12-27 21:00:50 | Moragaswewa (Deduru Oya) | 1.08 | 🟢 Normal | -0.011 |  |
| 2026-12-27 21:00:49 | Magura (Kalu Ganga) | 2.58 | 🟢 Normal | 0.208 | 🔺 Rising |
| 2026-12-27 21:00:24 | Nakkala (Kumbukkan Oya) | 1.33 | 🟢 Normal | -0.011 |  |
| 2026-12-27 21:00:18 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-27 20:17:50 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 20:04:47 | Thawalama (Gin Ganga) | 2.69 | 🟢 Normal | 0.323 | 🔺 Rising |
| 2026-12-27 21:01:10 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.232 | 🔺 Rising |
| 2026-12-27 21:00:49 | Magura (Kalu Ganga) | 2.58 | 🟢 Normal | 0.208 | 🔺 Rising |
| 2026-12-27 20:05:49 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-27 20:16:09 | Ellagawa (Kalu Ganga) | 4.95 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-27 20:03:03 | Norwood (Kelani Ganga) | 1.27 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-27 21:02:25 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-27 20:06:08 | Thalgahagoda (Nilwala Ganga) | 0.62 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-27 20:02:15 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.014 | 🔺 Rising |
| 2026-12-27 18:00:31 | Thanthirimale (Malwathu Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 18:02:35 | Weraganthota (Mahaweli Ganga) | -1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:00:18 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:01:52 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 20:09:18 | Giriulla (Maha Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:01:45 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-27 20:04:49 | Hanwella (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-27 20:01:59 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-27 20:03:01 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:02:46 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-27 20:08:54 | Rathnapura (Kalu Ganga) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 20:06:09 | Urawa (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-27 20:04:38 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-27 20:17:50 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-27 20:11:54 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | -0.009 |  |
| 2026-12-27 20:02:59 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | -0.010 |  |
| 2026-12-27 19:05:17 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-27 20:01:32 | Padiyathalawa (Maduru Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-27 21:00:24 | Nakkala (Kumbukkan Oya) | 1.33 | 🟢 Normal | -0.011 |  |
| 2026-12-27 21:00:50 | Moragaswewa (Deduru Oya) | 1.08 | 🟢 Normal | -0.011 |  |
| 2026-12-27 20:03:09 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.35 | 🟢 Normal | -0.014 |  |
| 2026-12-27 20:03:34 | Dunamale (Aththanagalu Oya) | 1.12 | 🟢 Normal | -0.016 |  |
| 2026-12-27 20:11:08 | Baddegama (Gin Ganga) | 1.35 | 🟢 Normal | -0.019 |  |
| 2026-12-27 20:01:45 | Siyambalanduwa (Heda Oya) | 1.21 | 🟢 Normal | -0.020 |  |
| 2026-12-27 20:06:30 | Panadugama (Nilwala Ganga) | 3.25 | 🟢 Normal | -0.028 |  |
| 2026-12-27 20:02:06 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | -0.045 |  |
| 2026-12-27 20:05:35 | Glencourse (Kelani Ganga) | 8.92 | 🟢 Normal | -0.047 |  |
| 2026-12-27 20:04:31 | Manampitiya (Mahaweli Ganga) | 2.27 | 🟢 Normal | -0.052 |  |
| 2026-12-27 21:02:33 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.067 |  |
| 2026-12-27 21:01:22 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | -0.131 |  |

## River Water Level Charts by Station

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)