# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--17_21:02:42-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **345,294 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **19** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 21:02:42 | Siyambalanduwa (Heda Oya) | 0.90 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-17 21:02:37 | Thalgahagoda (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-17 21:02:22 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 21:02:15 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-17 21:02:11 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | -0.060 |  |
| 2026-12-17 21:02:11 | Hanwella (Kelani Ganga) | 1.71 | 🟢 Normal | -0.010 |  |
| 2026-12-17 21:01:54 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-17 21:01:41 | Peradeniya (Mahaweli Ganga) | 2.89 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-17 21:01:41 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.031 |  |
| 2026-12-17 21:01:29 | Manampitiya (Mahaweli Ganga) | 2.34 | 🟢 Normal | -0.042 |  |
| 2026-12-17 21:01:23 | Ellagawa (Kalu Ganga) | 5.14 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-17 21:01:21 | Moraketiya (Walawe Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-17 21:01:20 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.000 |  |
| 2026-12-17 21:01:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | -0.021 |  |
| 2026-12-17 21:00:52 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-17 21:00:43 | Nakkala (Kumbukkan Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-17 21:00:13 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:32:25 | Panadugama (Nilwala Ganga) | 3.28 | 🟢 Normal | -0.014 |  |
| 2026-12-17 20:25:28 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | 0.009 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 18:02:48 | Weraganthota (Mahaweli Ganga) | 0.14 | 🟢 Normal | 1.382 | 🔺 Rising |
| 2026-12-17 21:01:41 | Peradeniya (Mahaweli Ganga) | 2.89 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-17 21:02:37 | Thalgahagoda (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-17 21:02:42 | Siyambalanduwa (Heda Oya) | 0.90 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-17 20:03:48 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-17 21:01:23 | Ellagawa (Kalu Ganga) | 5.14 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-17 20:05:37 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-17 20:25:28 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-17 21:01:20 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.000 |  |
| 2026-12-17 21:00:13 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:05:42 | Moragaswewa (Deduru Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:01:49 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:11:29 | Giriulla (Maha Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:00:13 | Magura (Kalu Ganga) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-17 19:06:12 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:03:40 | Padiyathalawa (Maduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:03:11 | Glencourse (Kelani Ganga) | 9.93 | 🟢 Normal | 0.000 |  |
| 2026-12-17 21:01:21 | Moraketiya (Walawe Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:06:24 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:03:36 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:07:30 | Holombuwa (Kelani Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:30 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-17 21:00:52 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-17 21:02:22 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:01:00 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:07:19 | Rathnapura (Kalu Ganga) | 1.46 | 🟢 Normal | -0.010 |  |
| 2026-12-17 21:02:15 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-17 21:02:11 | Hanwella (Kelani Ganga) | 1.71 | 🟢 Normal | -0.010 |  |
| 2026-12-17 21:01:54 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-17 20:04:40 | Badalgama (Maha Oya) | 2.77 | 🟢 Normal | -0.010 |  |
| 2026-12-17 21:00:43 | Nakkala (Kumbukkan Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-17 20:04:00 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-17 20:32:25 | Panadugama (Nilwala Ganga) | 3.28 | 🟢 Normal | -0.014 |  |
| 2026-12-17 18:02:45 | Galgamuwa (Mee Oya) | 0.95 | 🟢 Normal | -0.020 |  |
| 2026-12-17 21:01:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | -0.021 |  |
| 2026-12-17 21:01:41 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.031 |  |
| 2026-12-17 21:01:29 | Manampitiya (Mahaweli Ganga) | 2.34 | 🟢 Normal | -0.042 |  |
| 2026-12-17 21:02:11 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | -0.060 |  |
| 2026-12-17 20:02:33 | Dunamale (Aththanagalu Oya) | 1.80 | 🟢 Normal | -1.525 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)