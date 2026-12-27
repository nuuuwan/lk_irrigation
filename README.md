# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_13:19:43-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,973 measurements** from **39** stations.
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
| 2026-12-27 13:19:43 | Galgamuwa (Mee Oya) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:18:31 | Magura (Kalu Ganga) | 1.77 | 🟢 Normal | -0.027 |  |
| 2026-12-27 13:14:45 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:12:18 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:11:40 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:10:00 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | -0.086 |  |
| 2026-12-27 13:08:46 | Thaldena (Mahaweli Ganga) | 0.86 | 🟢 Normal | -0.009 |  |
| 2026-12-27 13:08:13 | Panadugama (Nilwala Ganga) | 3.48 | 🟢 Normal | -0.038 |  |
| 2026-12-27 13:08:04 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.00 | 🟢 Normal | -0.054 |  |
| 2026-12-27 13:07:23 | Katharagama (Menik Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:06:55 | Putupaula (Kalu Ganga) | 0.46 | 🟢 Normal | -0.037 |  |
| 2026-12-27 13:06:19 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-27 13:06:13 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:06:09 | Holombuwa (Kelani Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:05:28 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 13:05:22 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | -0.010 |  |
| 2026-12-27 13:05:22 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-27 13:05:05 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | -0.050 |  |
| 2026-12-27 13:04:34 | Norwood (Kelani Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:03:33 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | -0.019 |  |
| 2026-12-27 13:03:16 | Hanwella (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:02:59 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | -0.021 |  |
| 2026-12-27 13:02:52 | Siyambalanduwa (Heda Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-27 13:02:50 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:02:40 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-27 13:02:33 | Moraketiya (Walawe Ganga) | 1.50 | 🟢 Normal | -0.252 |  |
| 2026-12-27 13:02:25 | Baddegama (Gin Ganga) | 1.57 | 🟢 Normal | -0.049 |  |
| 2026-12-27 13:01:58 | Manampitiya (Mahaweli Ganga) | 2.95 | 🟢 Normal | -0.035 |  |
| 2026-12-27 13:01:55 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:01:48 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | -0.011 |  |
| 2026-12-27 13:01:40 | Ellagawa (Kalu Ganga) | 5.03 | 🟢 Normal | -0.020 |  |
| 2026-12-27 13:01:33 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:01:31 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:01:28 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | -0.011 |  |
| 2026-12-27 13:01:20 | Weraganthota (Mahaweli Ganga) | -1.08 | 🟢 Normal | -0.121 |  |
| 2026-12-27 13:01:20 | Padiyathalawa (Maduru Oya) | 1.31 | 🟢 Normal | -0.011 |  |
| 2026-12-27 13:00:54 | Thanthirimale (Malwathu Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:00:38 | Rathnapura (Kalu Ganga) | 1.50 | 🟢 Normal | -0.047 |  |
| 2026-12-27 13:00:15 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 13:05:22 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-27 13:05:28 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 13:06:19 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-27 13:01:33 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:14:45 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:02:50 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:19:43 | Galgamuwa (Mee Oya) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:11:40 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:04:34 | Norwood (Kelani Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:03:16 | Hanwella (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:01:55 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:07:23 | Katharagama (Menik Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:06:13 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:06:09 | Holombuwa (Kelani Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:00:54 | Thanthirimale (Malwathu Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:12:18 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:01:31 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:08:46 | Thaldena (Mahaweli Ganga) | 0.86 | 🟢 Normal | -0.009 |  |
| 2026-12-27 13:02:52 | Siyambalanduwa (Heda Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-27 13:05:22 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | -0.010 |  |
| 2026-12-27 13:00:15 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | -0.010 |  |
| 2026-12-27 13:02:40 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-27 13:01:28 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | -0.011 |  |
| 2026-12-27 13:01:20 | Padiyathalawa (Maduru Oya) | 1.31 | 🟢 Normal | -0.011 |  |
| 2026-12-27 13:01:48 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | -0.011 |  |
| 2026-12-27 13:03:33 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | -0.019 |  |
| 2026-12-27 13:01:40 | Ellagawa (Kalu Ganga) | 5.03 | 🟢 Normal | -0.020 |  |
| 2026-12-27 13:02:59 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | -0.021 |  |
| 2026-12-27 13:18:31 | Magura (Kalu Ganga) | 1.77 | 🟢 Normal | -0.027 |  |
| 2026-12-27 13:01:58 | Manampitiya (Mahaweli Ganga) | 2.95 | 🟢 Normal | -0.035 |  |
| 2026-12-27 13:06:55 | Putupaula (Kalu Ganga) | 0.46 | 🟢 Normal | -0.037 |  |
| 2026-12-27 13:08:13 | Panadugama (Nilwala Ganga) | 3.48 | 🟢 Normal | -0.038 |  |
| 2026-12-27 13:00:38 | Rathnapura (Kalu Ganga) | 1.50 | 🟢 Normal | -0.047 |  |
| 2026-12-27 13:02:25 | Baddegama (Gin Ganga) | 1.57 | 🟢 Normal | -0.049 |  |
| 2026-12-27 13:05:05 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | -0.050 |  |
| 2026-12-27 13:08:04 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.00 | 🟢 Normal | -0.054 |  |
| 2026-12-27 13:10:00 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | -0.086 |  |
| 2026-12-27 13:01:20 | Weraganthota (Mahaweli Ganga) | -1.08 | 🟢 Normal | -0.121 |  |
| 2026-12-27 13:02:33 | Moraketiya (Walawe Ganga) | 1.50 | 🟢 Normal | -0.252 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)