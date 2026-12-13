# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_12:11:09-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,385 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 12:11:09 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:09:56 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | -0.018 |  |
| 2026-12-13 12:09:36 | Magura (Kalu Ganga) | 1.74 | 🟢 Normal | -0.058 |  |
| 2026-12-13 12:08:30 | Galgamuwa (Mee Oya) | 0.85 | 🟢 Normal | -36.000 |  |
| 2026-12-13 12:08:29 | Galgamuwa (Mee Oya) | 0.86 | 🟢 Normal | -36.000 |  |
| 2026-12-13 12:07:08 | Nakkala (Kumbukkan Oya) | 1.69 | 🟢 Normal | -0.027 |  |
| 2026-12-13 12:06:17 | Holombuwa (Kelani Ganga) | 0.71 | 🟢 Normal | -0.032 |  |
| 2026-12-13 12:05:58 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-13 12:05:04 | Glencourse (Kelani Ganga) | 10.08 | 🟢 Normal | -0.041 |  |
| 2026-12-13 12:04:45 | Ellagawa (Kalu Ganga) | 5.69 | 🟢 Normal | -0.057 |  |
| 2026-12-13 12:04:37 | Badalgama (Maha Oya) | 2.98 | 🟢 Normal | -0.010 |  |
| 2026-12-13 12:04:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.47 | 🟢 Normal | -0.019 |  |
| 2026-12-13 12:04:23 | Manampitiya (Mahaweli Ganga) | 4.88 | 🟠 Minor Flood | -0.031 |  |
| 2026-12-13 12:04:21 | Urawa (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:04:10 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.012 |  |
| 2026-12-13 12:04:03 | Moragaswewa (Deduru Oya) | 3.33 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-13 12:03:50 | Thaldena (Mahaweli Ganga) | 1.03 | 🟢 Normal | -0.029 |  |
| 2026-12-13 12:03:28 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | -0.020 |  |
| 2026-12-13 12:03:25 | Panadugama (Nilwala Ganga) | 3.53 | 🟢 Normal | -0.012 |  |
| 2026-12-13 12:03:04 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-13 12:02:58 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:02:47 | Hanwella (Kelani Ganga) | 2.28 | 🟢 Normal | -0.080 |  |
| 2026-12-13 12:02:39 | Putupaula (Kalu Ganga) | 0.58 | 🟢 Normal | -0.116 |  |
| 2026-12-13 12:02:35 | Giriulla (Maha Oya) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:02:33 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 12:02:22 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:02:20 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:02:12 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | -0.020 |  |
| 2026-12-13 12:02:07 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:02:05 | Siyambalanduwa (Heda Oya) | 1.32 | 🟢 Normal | -0.030 |  |
| 2026-12-13 12:02:02 | Peradeniya (Mahaweli Ganga) | 3.34 | 🟢 Normal | -0.089 |  |
| 2026-12-13 12:01:52 | Thanthirimale (Malwathu Oya) | 2.92 | 🟢 Normal | -0.030 |  |
| 2026-12-13 12:01:29 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:01:24 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:00:57 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | -0.052 |  |
| 2026-12-13 12:00:56 | Weraganthota (Mahaweli Ganga) | -0.34 | 🟢 Normal | -0.133 |  |
| 2026-12-13 12:00:40 | Thalgahagoda (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.033 |  |
| 2026-12-13 12:00:09 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:00:04 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 12:04:23 | Manampitiya (Mahaweli Ganga) | 4.88 | 🟠 Minor Flood | -0.031 |  |
| 2026-12-13 12:04:03 | Moragaswewa (Deduru Oya) | 3.33 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-13 12:05:58 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-13 12:02:33 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 12:00:09 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:02:20 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:02:35 | Giriulla (Maha Oya) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:00:04 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:01:24 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:02:58 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:01:29 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:11:09 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:02:07 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:04:21 | Urawa (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:02:22 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-13 12:03:04 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-13 12:04:37 | Badalgama (Maha Oya) | 2.98 | 🟢 Normal | -0.010 |  |
| 2026-12-13 12:03:25 | Panadugama (Nilwala Ganga) | 3.53 | 🟢 Normal | -0.012 |  |
| 2026-12-13 12:04:10 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.012 |  |
| 2026-12-13 12:09:56 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | -0.018 |  |
| 2026-12-13 12:04:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.47 | 🟢 Normal | -0.019 |  |
| 2026-12-13 12:03:28 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | -0.020 |  |
| 2026-12-13 12:02:12 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | -0.020 |  |
| 2026-12-13 12:07:08 | Nakkala (Kumbukkan Oya) | 1.69 | 🟢 Normal | -0.027 |  |
| 2026-12-13 12:03:50 | Thaldena (Mahaweli Ganga) | 1.03 | 🟢 Normal | -0.029 |  |
| 2026-12-13 12:01:52 | Thanthirimale (Malwathu Oya) | 2.92 | 🟢 Normal | -0.030 |  |
| 2026-12-13 12:02:05 | Siyambalanduwa (Heda Oya) | 1.32 | 🟢 Normal | -0.030 |  |
| 2026-12-13 12:06:17 | Holombuwa (Kelani Ganga) | 0.71 | 🟢 Normal | -0.032 |  |
| 2026-12-13 12:00:40 | Thalgahagoda (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.033 |  |
| 2026-12-13 12:05:04 | Glencourse (Kelani Ganga) | 10.08 | 🟢 Normal | -0.041 |  |
| 2026-12-13 12:00:57 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | -0.052 |  |
| 2026-12-13 12:04:45 | Ellagawa (Kalu Ganga) | 5.69 | 🟢 Normal | -0.057 |  |
| 2026-12-13 12:09:36 | Magura (Kalu Ganga) | 1.74 | 🟢 Normal | -0.058 |  |
| 2026-12-13 12:02:47 | Hanwella (Kelani Ganga) | 2.28 | 🟢 Normal | -0.080 |  |
| 2026-12-13 11:16:13 | Rathnapura (Kalu Ganga) | 1.65 | 🟢 Normal | -0.083 |  |
| 2026-12-13 12:02:02 | Peradeniya (Mahaweli Ganga) | 3.34 | 🟢 Normal | -0.089 |  |
| 2026-12-13 12:02:39 | Putupaula (Kalu Ganga) | 0.58 | 🟢 Normal | -0.116 |  |
| 2026-12-13 12:00:56 | Weraganthota (Mahaweli Ganga) | -0.34 | 🟢 Normal | -0.133 |  |
| 2026-12-13 12:08:30 | Galgamuwa (Mee Oya) | 0.85 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)