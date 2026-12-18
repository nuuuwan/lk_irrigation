# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--18_10:24:49-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **345,792 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 10:24:49 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:13:23 | Panadugama (Nilwala Ganga) | 3.11 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:13:10 | Dunamale (Aththanagalu Oya) | 1.16 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-18 10:11:26 | Peradeniya (Mahaweli Ganga) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:10:32 | Holombuwa (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:09:00 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-18 10:08:58 | Baddegama (Gin Ganga) | 1.13 | 🟢 Normal | -0.009 |  |
| 2026-12-18 10:08:23 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | -0.047 |  |
| 2026-12-18 10:08:15 | Urawa (Nilwala Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:07:33 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.18 | 🟢 Normal | -0.069 |  |
| 2026-12-18 10:07:22 | Rathnapura (Kalu Ganga) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:06:34 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | -0.010 |  |
| 2026-12-18 10:06:10 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:05:55 | Thanamalwila (Kirindi Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:05:27 | Horowpothana (Yan Oya) | 2.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 10:05:26 | Nakkala (Kumbukkan Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-18 10:05:06 | Thaldena (Mahaweli Ganga) | 0.72 | 🟢 Normal | -0.010 |  |
| 2026-12-18 10:04:46 | Magura (Kalu Ganga) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:04:17 | Putupaula (Kalu Ganga) | 0.54 | 🟢 Normal | -0.078 |  |
| 2026-12-18 10:04:13 | Manampitiya (Mahaweli Ganga) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:04:06 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:04:04 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 10:03:27 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | -0.020 |  |
| 2026-12-18 10:03:21 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.029 |  |
| 2026-12-18 10:03:18 | Padiyathalawa (Maduru Oya) | 0.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 10:03:10 | Badalgama (Maha Oya) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:02:57 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 10:02:42 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-18 10:02:39 | Glencourse (Kelani Ganga) | 9.92 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-18 10:02:29 | Thawalama (Gin Ganga) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:02:28 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:02:14 | Hanwella (Kelani Ganga) | 1.63 | 🟢 Normal | -0.010 |  |
| 2026-12-18 10:01:30 | Moragaswewa (Deduru Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-18 10:01:29 | Weraganthota (Mahaweli Ganga) | -1.26 | 🟢 Normal | -0.112 |  |
| 2026-12-18 10:01:27 | Giriulla (Maha Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:01:25 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:01:25 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:00:54 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:00:41 | Siyambalanduwa (Heda Oya) | 1.01 | 🟢 Normal | -0.069 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 10:09:00 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-18 10:13:10 | Dunamale (Aththanagalu Oya) | 1.16 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-18 10:02:39 | Glencourse (Kelani Ganga) | 9.92 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-18 10:05:27 | Horowpothana (Yan Oya) | 2.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 10:02:57 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 10:03:18 | Padiyathalawa (Maduru Oya) | 0.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 10:04:04 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 10:04:06 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:01:27 | Giriulla (Maha Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:02:28 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:04:46 | Magura (Kalu Ganga) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:06:10 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:13:23 | Panadugama (Nilwala Ganga) | 3.11 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:01:25 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:03:10 | Badalgama (Maha Oya) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:10:32 | Holombuwa (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:04:13 | Manampitiya (Mahaweli Ganga) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:07:22 | Rathnapura (Kalu Ganga) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:00:54 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:02:29 | Thawalama (Gin Ganga) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:11:26 | Peradeniya (Mahaweli Ganga) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:08:15 | Urawa (Nilwala Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:24:49 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:01:25 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:05:55 | Thanamalwila (Kirindi Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-18 10:08:58 | Baddegama (Gin Ganga) | 1.13 | 🟢 Normal | -0.009 |  |
| 2026-12-18 10:05:26 | Nakkala (Kumbukkan Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-18 10:05:06 | Thaldena (Mahaweli Ganga) | 0.72 | 🟢 Normal | -0.010 |  |
| 2026-12-18 10:02:42 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-18 10:06:34 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | -0.010 |  |
| 2026-12-18 10:01:30 | Moragaswewa (Deduru Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-18 10:02:14 | Hanwella (Kelani Ganga) | 1.63 | 🟢 Normal | -0.010 |  |
| 2026-12-18 10:03:27 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | -0.020 |  |
| 2026-12-18 10:03:21 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.029 |  |
| 2026-12-18 10:08:23 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | -0.047 |  |
| 2026-12-18 10:07:33 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.18 | 🟢 Normal | -0.069 |  |
| 2026-12-18 10:00:41 | Siyambalanduwa (Heda Oya) | 1.01 | 🟢 Normal | -0.069 |  |
| 2026-12-18 10:04:17 | Putupaula (Kalu Ganga) | 0.54 | 🟢 Normal | -0.078 |  |
| 2026-12-18 10:01:29 | Weraganthota (Mahaweli Ganga) | -1.26 | 🟢 Normal | -0.112 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)