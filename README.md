# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_19:27:51-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,527 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 19:27:51 | Thalgahagoda (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.022 |  |
| 2026-12-24 19:23:15 | Moragaswewa (Deduru Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:18:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.54 | 🟢 Normal | -0.031 |  |
| 2026-12-24 19:14:41 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.009 |  |
| 2026-12-24 19:12:57 | Dunamale (Aththanagalu Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:09:34 | Baddegama (Gin Ganga) | 1.78 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-24 19:09:19 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | -0.009 |  |
| 2026-12-24 19:08:38 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:08:34 | Putupaula (Kalu Ganga) | 0.47 | 🟢 Normal | -0.035 |  |
| 2026-12-24 19:07:30 | Ellagawa (Kalu Ganga) | 4.64 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:06:49 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:06:23 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:04:45 | Peradeniya (Mahaweli Ganga) | 2.08 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-24 19:04:38 | Magura (Kalu Ganga) | 1.79 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-24 19:04:34 | Hanwella (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:04:19 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-24 19:04:11 | Thaldena (Mahaweli Ganga) | 0.75 | 🟢 Normal | -0.041 |  |
| 2026-12-24 19:04:05 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:03:29 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 19:03:24 | Manampitiya (Mahaweli Ganga) | 2.42 | 🟢 Normal | 0.217 | 🔺 Rising |
| 2026-12-24 19:03:22 | Moragaswewa (Deduru Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:03:01 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 19:02:46 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | -0.091 |  |
| 2026-12-24 19:02:41 | Siyambalanduwa (Heda Oya) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-24 19:02:36 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:02:32 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:02:28 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | -0.011 |  |
| 2026-12-24 19:02:22 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-24 19:02:21 | Padiyathalawa (Maduru Oya) | 1.75 | 🟢 Normal | -0.049 |  |
| 2026-12-24 19:02:18 | Katharagama (Menik Ganga) | 0.37 | 🟢 Normal | -0.031 |  |
| 2026-12-24 19:02:16 | Panadugama (Nilwala Ganga) | 3.45 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:01:35 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.061 |  |
| 2026-12-24 19:01:26 | Rathnapura (Kalu Ganga) | 1.09 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 19:01:23 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:01:12 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-24 19:01:07 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:00:12 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 19:03:24 | Manampitiya (Mahaweli Ganga) | 2.42 | 🟢 Normal | 0.217 | 🔺 Rising |
| 2026-12-24 19:09:34 | Baddegama (Gin Ganga) | 1.78 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-24 19:04:45 | Peradeniya (Mahaweli Ganga) | 2.08 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-24 19:04:19 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-24 19:02:22 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-24 19:04:38 | Magura (Kalu Ganga) | 1.79 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-24 18:02:09 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 19:03:01 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 18:00:14 | Weraganthota (Mahaweli Ganga) | -1.27 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-24 19:01:12 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-24 19:01:26 | Rathnapura (Kalu Ganga) | 1.09 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 19:03:29 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 18:10:34 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-24 19:23:15 | Moragaswewa (Deduru Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:06:49 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:02:36 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:08:38 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:02:32 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:04:34 | Hanwella (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:07:30 | Ellagawa (Kalu Ganga) | 4.64 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:02:16 | Panadugama (Nilwala Ganga) | 3.45 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:06:23 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:12:57 | Dunamale (Aththanagalu Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:04:05 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:01:07 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:01:23 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:14:41 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.009 |  |
| 2026-12-24 19:09:19 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | -0.009 |  |
| 2026-12-24 19:02:41 | Siyambalanduwa (Heda Oya) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-24 19:02:28 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | -0.011 |  |
| 2026-12-24 19:00:12 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | -0.020 |  |
| 2026-12-24 19:27:51 | Thalgahagoda (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.022 |  |
| 2026-12-24 19:18:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.54 | 🟢 Normal | -0.031 |  |
| 2026-12-24 19:02:18 | Katharagama (Menik Ganga) | 0.37 | 🟢 Normal | -0.031 |  |
| 2026-12-24 19:08:34 | Putupaula (Kalu Ganga) | 0.47 | 🟢 Normal | -0.035 |  |
| 2026-12-24 19:04:11 | Thaldena (Mahaweli Ganga) | 0.75 | 🟢 Normal | -0.041 |  |
| 2026-12-24 19:02:21 | Padiyathalawa (Maduru Oya) | 1.75 | 🟢 Normal | -0.049 |  |
| 2026-12-24 19:01:35 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.061 |  |
| 2026-12-24 19:02:46 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | -0.091 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)