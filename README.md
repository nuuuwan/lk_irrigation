# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--20_17:23:17-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,853 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 17:23:17 | Dunamale (Aththanagalu Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:13:52 | Baddegama (Gin Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:13:46 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:13:35 | Magura (Kalu Ganga) | 1.27 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-20 17:13:34 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:11:40 | Padiyathalawa (Maduru Oya) | 1.04 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-20 17:09:59 | Giriulla (Maha Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-20 17:09:57 | Nakkala (Kumbukkan Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:09:16 | Urawa (Nilwala Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-20 17:09:16 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:08:57 | Rathnapura (Kalu Ganga) | 1.20 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-20 17:08:22 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:07:48 | Glencourse (Kelani Ganga) | 9.42 | 🟢 Normal | -0.071 |  |
| 2026-12-20 17:07:38 | Thalgahagoda (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.031 |  |
| 2026-12-20 17:07:28 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.00 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-20 17:07:16 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | -0.018 |  |
| 2026-12-20 17:07:13 | Kithulgala (Kelani Ganga) | 1.93 | 🟢 Normal | 0.417 | 🔺 Rising |
| 2026-12-20 17:06:38 | Putupaula (Kalu Ganga) | 0.30 | 🟢 Normal | -0.061 |  |
| 2026-12-20 17:06:19 | Peradeniya (Mahaweli Ganga) | 2.15 | 🟢 Normal | -0.050 |  |
| 2026-12-20 17:05:34 | Thaldena (Mahaweli Ganga) | 0.91 | 🟢 Normal | -0.020 |  |
| 2026-12-20 17:05:14 | Badalgama (Maha Oya) | 2.59 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:04:14 | Ellagawa (Kalu Ganga) | 4.71 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:04:07 | Thanthirimale (Malwathu Oya) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-12-20 17:04:06 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:03:54 | Pitabeddara (Nilwala Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-20 17:03:16 | Manampitiya (Mahaweli Ganga) | 2.43 | 🟢 Normal | -0.010 |  |
| 2026-12-20 17:02:29 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 17:02:22 | Panadugama (Nilwala Ganga) | 3.60 | 🟢 Normal | -0.035 |  |
| 2026-12-20 17:02:18 | Holombuwa (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:02:15 | Hanwella (Kelani Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:02:06 | Weraganthota (Mahaweli Ganga) | -1.26 | 🟢 Normal | -0.020 |  |
| 2026-12-20 17:01:58 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:01:43 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:01:34 | Thawalama (Gin Ganga) | 1.54 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-20 17:01:17 | Katharagama (Menik Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:01:08 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:01:02 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:00:59 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:00:15 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-20 16:54:09 | Badalgama (Maha Oya) | 2.59 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 17:07:13 | Kithulgala (Kelani Ganga) | 1.93 | 🟢 Normal | 0.417 | 🔺 Rising |
| 2026-12-20 17:01:34 | Thawalama (Gin Ganga) | 1.54 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-20 17:07:28 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.00 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-20 17:08:57 | Rathnapura (Kalu Ganga) | 1.20 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-20 17:11:40 | Padiyathalawa (Maduru Oya) | 1.04 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-20 17:13:35 | Magura (Kalu Ganga) | 1.27 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-20 17:02:29 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 17:01:58 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:09:57 | Nakkala (Kumbukkan Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:01:02 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:01:43 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:13:34 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:00:59 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:13:46 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:02:15 | Hanwella (Kelani Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:04:14 | Ellagawa (Kalu Ganga) | 4.71 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:13:52 | Baddegama (Gin Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:08:22 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:04:06 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:23:17 | Dunamale (Aththanagalu Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:01:17 | Katharagama (Menik Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:05:14 | Badalgama (Maha Oya) | 2.59 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:02:18 | Holombuwa (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:09:16 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:01:08 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:03:54 | Pitabeddara (Nilwala Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-20 17:09:59 | Giriulla (Maha Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-20 17:03:16 | Manampitiya (Mahaweli Ganga) | 2.43 | 🟢 Normal | -0.010 |  |
| 2026-12-20 17:09:16 | Urawa (Nilwala Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-20 17:00:15 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-20 17:07:16 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | -0.018 |  |
| 2026-12-20 17:04:07 | Thanthirimale (Malwathu Oya) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-12-20 17:05:34 | Thaldena (Mahaweli Ganga) | 0.91 | 🟢 Normal | -0.020 |  |
| 2026-12-20 17:02:06 | Weraganthota (Mahaweli Ganga) | -1.26 | 🟢 Normal | -0.020 |  |
| 2026-12-20 17:07:38 | Thalgahagoda (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.031 |  |
| 2026-12-20 17:02:22 | Panadugama (Nilwala Ganga) | 3.60 | 🟢 Normal | -0.035 |  |
| 2026-12-20 17:06:19 | Peradeniya (Mahaweli Ganga) | 2.15 | 🟢 Normal | -0.050 |  |
| 2026-12-20 17:06:38 | Putupaula (Kalu Ganga) | 0.30 | 🟢 Normal | -0.061 |  |
| 2026-12-20 17:07:48 | Glencourse (Kelani Ganga) | 9.42 | 🟢 Normal | -0.071 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)