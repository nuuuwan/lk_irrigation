# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_05:35:34-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,662 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **28** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 05:35:34 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | -0.006 |  |
| 2026-12-27 05:33:48 | Thawalama (Gin Ganga) | 1.89 | 🟢 Normal | -0.020 |  |
| 2026-12-27 05:21:01 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | -0.059 |  |
| 2026-12-27 05:20:37 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:15:38 | Panadugama (Nilwala Ganga) | 3.84 | 🟢 Normal | -0.037 |  |
| 2026-12-27 05:11:47 | Hanwella (Kelani Ganga) | 0.71 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-27 05:10:39 | Baddegama (Gin Ganga) | 1.72 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-27 05:10:18 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | -0.009 |  |
| 2026-12-27 05:10:07 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:08:08 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.088 |  |
| 2026-12-27 05:07:43 | Thaldena (Mahaweli Ganga) | 0.90 | 🟢 Normal | -0.013 |  |
| 2026-12-27 05:06:07 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | -0.010 |  |
| 2026-12-27 05:06:06 | Badalgama (Maha Oya) | 2.39 | 🟢 Normal | -0.010 |  |
| 2026-12-27 05:05:39 | Magura (Kalu Ganga) | 1.87 | 🟢 Normal | 0.005 |  |
| 2026-12-27 05:05:00 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:04:17 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-27 05:03:49 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:03:12 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:03:04 | Nakkala (Kumbukkan Oya) | 1.49 | 🟢 Normal | -0.020 |  |
| 2026-12-27 05:02:54 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:02:48 | Dunamale (Aththanagalu Oya) | 1.12 | 🟢 Normal | 0.163 | 🔺 Rising |
| 2026-12-27 05:02:41 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:02:41 | Rathnapura (Kalu Ganga) | 1.98 | 🟢 Normal | -0.042 |  |
| 2026-12-27 05:02:30 | Kithulgala (Kelani Ganga) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-27 05:02:20 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-27 05:02:10 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-27 05:01:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.90 | 🟡 Alert | 4.397 | 🔺 Rising |
| 2026-12-27 05:01:46 | Peradeniya (Mahaweli Ganga) | 2.04 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 05:01:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.90 | 🟡 Alert | 4.397 | 🔺 Rising |
| 2026-12-27 05:01:24 | Manampitiya (Mahaweli Ganga) | 3.09 | 🟡 Alert | -0.030 |  |
| 2026-12-26 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.65 | 🟢 Normal | 0.193 | 🔺 Rising |
| 2026-12-27 05:02:48 | Dunamale (Aththanagalu Oya) | 1.12 | 🟢 Normal | 0.163 | 🔺 Rising |
| 2026-12-27 04:03:05 | Glencourse (Kelani Ganga) | 9.14 | 🟢 Normal | 0.159 | 🔺 Rising |
| 2026-12-27 05:10:39 | Baddegama (Gin Ganga) | 1.72 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-27 05:11:47 | Hanwella (Kelani Ganga) | 0.71 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-27 05:02:10 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-27 05:04:17 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-26 17:11:31 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 05:05:39 | Magura (Kalu Ganga) | 1.87 | 🟢 Normal | 0.005 |  |
| 2026-12-27 05:03:49 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:02:41 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:01:22 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:03:58 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:20:37 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:03:12 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:01:17 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:05:00 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:10:07 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:00:41 | Siyambalanduwa (Heda Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:02:14 | Thanthirimale (Malwathu Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:01:23 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:01:37 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 05:35:34 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | -0.006 |  |
| 2026-12-27 05:10:18 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | -0.009 |  |
| 2026-12-27 05:06:07 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | -0.010 |  |
| 2026-12-27 05:06:06 | Badalgama (Maha Oya) | 2.39 | 🟢 Normal | -0.010 |  |
| 2026-12-27 05:02:30 | Kithulgala (Kelani Ganga) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-27 05:02:20 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-27 05:00:47 | Thalgahagoda (Nilwala Ganga) | 0.78 | 🟢 Normal | -0.011 |  |
| 2026-12-27 05:07:43 | Thaldena (Mahaweli Ganga) | 0.90 | 🟢 Normal | -0.013 |  |
| 2026-12-27 05:03:04 | Nakkala (Kumbukkan Oya) | 1.49 | 🟢 Normal | -0.020 |  |
| 2026-12-27 05:01:46 | Peradeniya (Mahaweli Ganga) | 2.04 | 🟢 Normal | -0.020 |  |
| 2026-12-27 05:33:48 | Thawalama (Gin Ganga) | 1.89 | 🟢 Normal | -0.020 |  |
| 2026-12-27 05:15:38 | Panadugama (Nilwala Ganga) | 3.84 | 🟢 Normal | -0.037 |  |
| 2026-12-27 05:02:41 | Rathnapura (Kalu Ganga) | 1.98 | 🟢 Normal | -0.042 |  |
| 2026-12-27 05:21:01 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | -0.059 |  |
| 2026-12-27 05:08:08 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.088 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)