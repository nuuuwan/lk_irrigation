# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_15:04:22-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,492 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **31** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 15:04:22 | Horowpothana (Yan Oya) | 2.23 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-13 15:04:12 | Urawa (Nilwala Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:04:12 | Thanthirimale (Malwathu Oya) | 2.72 | 🟢 Normal | -0.063 |  |
| 2026-12-13 15:04:05 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:04:03 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-13 15:04:01 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:03:33 | Glencourse (Kelani Ganga) | 9.97 | 🟢 Normal | -0.053 |  |
| 2026-12-13 15:03:20 | Galgamuwa (Mee Oya) | 1.01 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-13 15:03:17 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | -0.019 |  |
| 2026-12-13 15:03:16 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:03:12 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-13 15:03:01 | Hanwella (Kelani Ganga) | 2.06 | 🟢 Normal | -0.070 |  |
| 2026-12-13 15:03:00 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:03:00 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.104 | 🔺 Rising |
| 2026-12-13 15:02:49 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:02:31 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | -0.010 |  |
| 2026-12-13 15:02:30 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-13 15:02:26 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 15:02:25 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:02:23 | Panadugama (Nilwala Ganga) | 3.46 | 🟢 Normal | -0.037 |  |
| 2026-12-13 15:02:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | -0.012 |  |
| 2026-12-13 15:02:01 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:01:58 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:01:39 | Peradeniya (Mahaweli Ganga) | 3.20 | 🟢 Normal | -0.059 |  |
| 2026-12-13 15:01:05 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:01:03 | Weraganthota (Mahaweli Ganga) | -0.31 | 🟢 Normal | -0.030 |  |
| 2026-12-13 15:00:58 | Wellawaya (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:00:50 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:00:42 | Manampitiya (Mahaweli Ganga) | 4.75 | 🟠 Minor Flood | -0.063 |  |
| 2026-12-13 14:29:22 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:25:32 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 15:00:42 | Manampitiya (Mahaweli Ganga) | 4.75 | 🟠 Minor Flood | -0.063 |  |
| 2026-12-13 14:05:32 | Moragaswewa (Deduru Oya) | 3.68 | 🟢 Normal | 0.161 | 🔺 Rising |
| 2026-12-13 15:03:00 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.104 | 🔺 Rising |
| 2026-12-13 14:02:59 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-13 15:03:12 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-13 15:03:20 | Galgamuwa (Mee Oya) | 1.01 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-13 15:04:22 | Horowpothana (Yan Oya) | 2.23 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-13 15:02:26 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 15:00:58 | Wellawaya (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:02:25 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:01:58 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:02:01 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:01:05 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:04:01 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:03:00 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:05:55 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:03:16 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:02:49 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:09:48 | Holombuwa (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:03:52 | Rathnapura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:04:12 | Urawa (Nilwala Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:04:05 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:02:31 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | -0.010 |  |
| 2026-12-13 15:02:30 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-13 15:04:03 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-13 15:02:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | -0.012 |  |
| 2026-12-13 13:15:14 | Baddegama (Gin Ganga) | 1.36 | 🟢 Normal | -0.018 |  |
| 2026-12-13 14:05:29 | Nakkala (Kumbukkan Oya) | 1.66 | 🟢 Normal | -0.019 |  |
| 2026-12-13 15:03:17 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | -0.019 |  |
| 2026-12-13 15:01:03 | Weraganthota (Mahaweli Ganga) | -0.31 | 🟢 Normal | -0.030 |  |
| 2026-12-13 15:02:23 | Panadugama (Nilwala Ganga) | 3.46 | 🟢 Normal | -0.037 |  |
| 2026-12-13 14:07:15 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.038 |  |
| 2026-12-13 15:03:33 | Glencourse (Kelani Ganga) | 9.97 | 🟢 Normal | -0.053 |  |
| 2026-12-13 14:03:23 | Thalgahagoda (Nilwala Ganga) | 0.67 | 🟢 Normal | -0.057 |  |
| 2026-12-13 15:01:39 | Peradeniya (Mahaweli Ganga) | 3.20 | 🟢 Normal | -0.059 |  |
| 2026-12-13 15:04:12 | Thanthirimale (Malwathu Oya) | 2.72 | 🟢 Normal | -0.063 |  |
| 2026-12-13 14:04:30 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | -0.067 |  |
| 2026-12-13 15:03:01 | Hanwella (Kelani Ganga) | 2.06 | 🟢 Normal | -0.070 |  |
| 2026-12-13 14:02:15 | Moraketiya (Walawe Ganga) | 1.20 | 🟢 Normal | -0.497 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)