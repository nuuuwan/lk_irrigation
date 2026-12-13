# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_16:03:06-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,521 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **19** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 16:03:06 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | 0.000 |  |
| 2026-12-13 16:02:58 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | -0.050 |  |
| 2026-12-13 16:02:51 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 16:02:44 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-13 16:02:36 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | -0.112 |  |
| 2026-12-13 16:02:14 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 16:01:55 | Thaldena (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 16:01:54 | Ellagawa (Kalu Ganga) | 5.65 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-13 16:01:27 | Wellawaya (Kirindi Oya) | 0.85 | 🟢 Normal | -0.188 |  |
| 2026-12-13 16:01:23 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-13 16:01:22 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | -0.041 |  |
| 2026-12-13 16:01:19 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | 0.134 | 🔺 Rising |
| 2026-12-13 16:01:15 | Weraganthota (Mahaweli Ganga) | -0.42 | 🟢 Normal | -0.110 |  |
| 2026-12-13 16:01:01 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-13 16:00:40 | Manampitiya (Mahaweli Ganga) | 4.63 | 🟠 Minor Flood | -0.120 |  |
| 2026-12-13 15:22:49 | Thalgahagoda (Nilwala Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:21:04 | Thalgahagoda (Nilwala Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:20:03 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:12:56 | Moragaswewa (Deduru Oya) | 3.72 | 🟢 Normal | 0.036 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 16:00:40 | Manampitiya (Mahaweli Ganga) | 4.63 | 🟠 Minor Flood | -0.120 |  |
| 2026-12-13 16:01:19 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | 0.134 | 🔺 Rising |
| 2026-12-13 15:03:00 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.104 | 🔺 Rising |
| 2026-12-13 15:05:58 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-13 16:01:01 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-13 15:12:56 | Moragaswewa (Deduru Oya) | 3.72 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-13 15:04:22 | Horowpothana (Yan Oya) | 2.23 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-13 16:02:44 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-13 16:01:54 | Ellagawa (Kalu Ganga) | 5.65 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-13 16:01:55 | Thaldena (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 15:02:26 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 15:06:28 | Rathnapura (Kalu Ganga) | 1.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 15:02:25 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:01:58 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:02:01 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:01:05 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 16:01:23 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:20:03 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 16:02:51 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 16:03:06 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:04:12 | Urawa (Nilwala Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:22:49 | Thalgahagoda (Nilwala Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-13 16:02:14 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 15:04:03 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-13 15:06:37 | Holombuwa (Kelani Ganga) | 0.68 | 🟢 Normal | -0.011 |  |
| 2026-12-13 15:02:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | -0.012 |  |
| 2026-12-13 15:09:03 | Nakkala (Kumbukkan Oya) | 1.64 | 🟢 Normal | -0.019 |  |
| 2026-12-13 15:06:18 | Magura (Kalu Ganga) | 1.65 | 🟢 Normal | -0.020 |  |
| 2026-12-13 15:02:23 | Panadugama (Nilwala Ganga) | 3.46 | 🟢 Normal | -0.037 |  |
| 2026-12-13 16:01:22 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | -0.041 |  |
| 2026-12-13 16:02:58 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | -0.050 |  |
| 2026-12-13 15:01:39 | Peradeniya (Mahaweli Ganga) | 3.20 | 🟢 Normal | -0.059 |  |
| 2026-12-13 15:04:12 | Thanthirimale (Malwathu Oya) | 2.72 | 🟢 Normal | -0.063 |  |
| 2026-12-13 15:03:01 | Hanwella (Kelani Ganga) | 2.06 | 🟢 Normal | -0.070 |  |
| 2026-12-13 15:07:09 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | -0.092 |  |
| 2026-12-13 16:01:15 | Weraganthota (Mahaweli Ganga) | -0.42 | 🟢 Normal | -0.110 |  |
| 2026-12-13 16:02:36 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | -0.112 |  |
| 2026-12-13 16:01:27 | Wellawaya (Kirindi Oya) | 0.85 | 🟢 Normal | -0.188 |  |
| 2026-12-13 15:07:24 | Baddegama (Gin Ganga) | 1.34 | 🟢 Normal | -2.250 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)