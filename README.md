# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_04:29:22-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,720 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 04:29:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.62 | 🟢 Normal | 0.014 | 🔺 Rising |
| 2026-12-26 04:20:53 | Peradeniya (Mahaweli Ganga) | 2.04 | 🟢 Normal | 0.000 |  |
| 2026-12-26 04:19:03 | Thalgahagoda (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-26 04:12:10 | Hanwella (Kelani Ganga) | 0.85 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-26 04:10:47 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-26 04:10:36 | Thawalama (Gin Ganga) | 1.95 | 🟢 Normal | -0.018 |  |
| 2026-12-26 04:09:03 | Siyambalanduwa (Heda Oya) | 2.65 | 🟢 Normal | 0.176 | 🔺 Rising |
| 2026-12-26 04:08:38 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-26 04:07:04 | Deraniyagala (Kelani Ganga) | 0.46 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-26 04:05:47 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-26 04:04:52 | Badalgama (Maha Oya) | 2.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 04:04:46 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | 1.149 | 🔺 Rising |
| 2026-12-26 04:04:41 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 04:04:16 | Manampitiya (Mahaweli Ganga) | 3.85 | 🟡 Alert | 0.000 |  |
| 2026-12-26 04:03:22 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | 0.150 | 🔺 Rising |
| 2026-12-26 04:03:12 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 1.149 | 🔺 Rising |
| 2026-12-26 04:03:00 | Giriulla (Maha Oya) | 1.28 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-26 04:02:42 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.138 |  |
| 2026-12-26 04:02:36 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 04:02:26 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 04:02:21 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 04:02:14 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-26 04:02:11 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.099 |  |
| 2026-12-26 04:02:09 | Nakkala (Kumbukkan Oya) | 1.94 | 🟢 Normal | -0.120 |  |
| 2026-12-26 04:02:09 | Rathnapura (Kalu Ganga) | 2.16 | 🟢 Normal | -0.069 |  |
| 2026-12-26 04:01:55 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-26 04:01:21 | Moragaswewa (Deduru Oya) | 1.25 | 🟢 Normal | -0.024 |  |
| 2026-12-26 04:00:23 | Magura (Kalu Ganga) | 2.55 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-26 04:00:21 | Glencourse (Kelani Ganga) | 9.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 04:00:18 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 04:04:16 | Manampitiya (Mahaweli Ganga) | 3.85 | 🟡 Alert | 0.000 |  |
| 2026-12-26 04:04:46 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | 1.149 | 🔺 Rising |
| 2026-12-26 04:09:03 | Siyambalanduwa (Heda Oya) | 2.65 | 🟢 Normal | 0.176 | 🔺 Rising |
| 2026-12-26 04:03:22 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | 0.150 | 🔺 Rising |
| 2026-12-26 03:11:02 | Ellagawa (Kalu Ganga) | 5.01 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-26 04:19:03 | Thalgahagoda (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-26 04:00:23 | Magura (Kalu Ganga) | 2.55 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-25 18:05:02 | Weraganthota (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-26 03:09:18 | Baddegama (Gin Ganga) | 2.12 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-26 04:07:04 | Deraniyagala (Kelani Ganga) | 0.46 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-26 04:05:47 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-26 03:03:04 | Panadugama (Nilwala Ganga) | 3.85 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-26 04:03:00 | Giriulla (Maha Oya) | 1.28 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-26 04:12:10 | Hanwella (Kelani Ganga) | 0.85 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-26 04:29:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.62 | 🟢 Normal | 0.014 | 🔺 Rising |
| 2026-12-26 04:01:55 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-26 04:00:21 | Glencourse (Kelani Ganga) | 9.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 04:04:52 | Badalgama (Maha Oya) | 2.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 04:02:26 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 04:02:21 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 04:02:36 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:05:12 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:10:44 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:01:38 | Padiyathalawa (Maduru Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-26 04:02:14 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-26 04:04:41 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 04:10:47 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:00:48 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-26 04:20:53 | Peradeniya (Mahaweli Ganga) | 2.04 | 🟢 Normal | 0.000 |  |
| 2026-12-26 04:08:38 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:02:56 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-26 04:00:18 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-26 04:10:36 | Thawalama (Gin Ganga) | 1.95 | 🟢 Normal | -0.018 |  |
| 2026-12-26 04:01:21 | Moragaswewa (Deduru Oya) | 1.25 | 🟢 Normal | -0.024 |  |
| 2026-12-26 04:02:09 | Rathnapura (Kalu Ganga) | 2.16 | 🟢 Normal | -0.069 |  |
| 2026-12-26 04:02:11 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.099 |  |
| 2026-12-26 03:08:27 | Urawa (Nilwala Ganga) | 1.30 | 🟢 Normal | -0.113 |  |
| 2026-12-26 04:02:09 | Nakkala (Kumbukkan Oya) | 1.94 | 🟢 Normal | -0.120 |  |
| 2026-12-26 04:02:42 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.138 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)