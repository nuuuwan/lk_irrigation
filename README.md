# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_11:18:28-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,212 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **14** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 11:18:28 | Pitabeddara (Nilwala Ganga) | 1.49 | 🟢 Normal | -0.016 |  |
| 2026-12-24 11:11:40 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.014 |  |
| 2026-12-24 11:10:32 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-24 11:09:20 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 11:09:10 | Magura (Kalu Ganga) | 2.12 | 🟢 Normal | -0.198 |  |
| 2026-12-24 11:08:54 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-24 11:07:47 | Baddegama (Gin Ganga) | 1.70 | 🟢 Normal | -0.019 |  |
| 2026-12-24 11:07:29 | Thawalama (Gin Ganga) | 1.79 | 🟢 Normal | -0.064 |  |
| 2026-12-24 11:07:04 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-24 11:06:58 | Manampitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-24 11:06:36 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 11:06:26 | Glencourse (Kelani Ganga) | 9.12 | 🟢 Normal | -0.022 |  |
| 2026-12-24 11:06:00 | Putupaula (Kalu Ganga) | 0.42 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-24 11:05:27 | Weraganthota (Mahaweli Ganga) | -1.18 | 🟢 Normal | 0.098 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 11:00:52 | Moraketiya (Walawe Ganga) | 1.36 | 🟢 Normal | 0.365 | 🔺 Rising |
| 2026-12-24 11:02:09 | Kithulgala (Kelani Ganga) | 1.44 | 🟢 Normal | 0.222 | 🔺 Rising |
| 2026-12-24 11:03:52 | Padiyathalawa (Maduru Oya) | 2.30 | 🟢 Normal | 0.152 | 🔺 Rising |
| 2026-12-24 11:05:27 | Weraganthota (Mahaweli Ganga) | -1.18 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-24 11:02:10 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-24 11:01:01 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-24 11:03:31 | Thaldena (Mahaweli Ganga) | 0.87 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-24 11:03:14 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 11:06:00 | Putupaula (Kalu Ganga) | 0.42 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-24 11:02:10 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 11:02:26 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 11:03:04 | Ellagawa (Kalu Ganga) | 4.74 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 11:09:20 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 11:06:58 | Manampitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-24 11:10:32 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-24 11:00:11 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-24 11:07:04 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-24 11:02:22 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-24 11:08:54 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-24 11:06:36 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 11:01:03 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 11:01:27 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 11:03:03 | Katharagama (Menik Ganga) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-12-24 11:02:29 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.32 | 🟢 Normal | -0.010 |  |
| 2026-12-24 11:02:54 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-24 11:01:49 | Siyambalanduwa (Heda Oya) | 0.85 | 🟢 Normal | -0.010 |  |
| 2026-12-24 11:02:11 | Thanthirimale (Malwathu Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-24 11:03:17 | Moragaswewa (Deduru Oya) | 0.50 | 🟢 Normal | -0.011 |  |
| 2026-12-24 11:11:40 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.014 |  |
| 2026-12-24 11:18:28 | Pitabeddara (Nilwala Ganga) | 1.49 | 🟢 Normal | -0.016 |  |
| 2026-12-24 11:05:00 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | -0.019 |  |
| 2026-12-24 11:07:47 | Baddegama (Gin Ganga) | 1.70 | 🟢 Normal | -0.019 |  |
| 2026-12-24 11:01:22 | Rathnapura (Kalu Ganga) | 1.16 | 🟢 Normal | -0.020 |  |
| 2026-12-24 11:02:42 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.022 |  |
| 2026-12-24 11:06:26 | Glencourse (Kelani Ganga) | 9.12 | 🟢 Normal | -0.022 |  |
| 2026-12-24 11:03:50 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | -0.029 |  |
| 2026-12-24 11:03:25 | Panadugama (Nilwala Ganga) | 3.89 | 🟢 Normal | -0.061 |  |
| 2026-12-24 11:07:29 | Thawalama (Gin Ganga) | 1.79 | 🟢 Normal | -0.064 |  |
| 2026-12-24 11:09:10 | Magura (Kalu Ganga) | 2.12 | 🟢 Normal | -0.198 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)