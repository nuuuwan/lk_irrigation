# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_07:03:26-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,610 measurements** from **39** stations.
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
| 2026-12-28 07:03:26 | Giriulla (Maha Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-28 07:03:20 | Magura (Kalu Ganga) | 3.75 | 🟢 Normal | -0.124 |  |
| 2026-12-28 07:03:19 | Ellagawa (Kalu Ganga) | 6.20 | 🟢 Normal | -0.110 |  |
| 2026-12-28 07:03:16 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-28 07:02:54 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | -0.021 |  |
| 2026-12-28 07:02:54 | Rathnapura (Kalu Ganga) | 2.34 | 🟢 Normal | -0.109 |  |
| 2026-12-28 07:02:50 | Nawalapitiya (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-28 07:02:48 | Dunamale (Aththanagalu Oya) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-28 07:01:54 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-28 07:01:22 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-28 07:01:21 | Peradeniya (Mahaweli Ganga) | 1.78 | 🟢 Normal | -0.061 |  |
| 2026-12-28 07:01:12 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 07:01:06 | Manampitiya (Mahaweli Ganga) | 1.96 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-28 07:00:50 | Thanthirimale (Malwathu Oya) | 1.42 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-28 07:00:49 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-28 07:00:29 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-28 07:00:28 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.108 | 🔺 Rising |
| 2026-12-28 06:33:10 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:26:02 | Panadugama (Nilwala Ganga) | 0.54 | 🟢 Normal | -9.796 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 06:12:17 | Baddegama (Gin Ganga) | 1.92 | 🟢 Normal | 108.000 | 🔺 Rising |
| 2026-12-28 06:05:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.48 | 🟢 Normal | 0.242 | 🔺 Rising |
| 2026-12-28 06:08:46 | Hanwella (Kelani Ganga) | 0.94 | 🟢 Normal | 0.142 | 🔺 Rising |
| 2026-12-28 06:02:48 | Putupaula (Kalu Ganga) | 1.05 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-28 07:00:28 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.108 | 🔺 Rising |
| 2026-12-28 07:00:29 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-28 05:00:09 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-28 07:01:06 | Manampitiya (Mahaweli Ganga) | 1.96 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-28 07:00:50 | Thanthirimale (Malwathu Oya) | 1.42 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-28 06:01:41 | Weraganthota (Mahaweli Ganga) | -1.12 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-28 07:03:16 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-28 07:00:49 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:05:05 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:03:50 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-28 07:01:12 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:21:48 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:07:10 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:09:17 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:02:56 | Siyambalanduwa (Heda Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:05:17 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:10:06 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 07:01:22 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:03:37 | Kuda Oya (Kirindi Oya) | 1.38 | 🟢 Normal | -0.005 |  |
| 2026-12-28 06:05:07 | Badalgama (Maha Oya) | 2.30 | 🟢 Normal | -0.010 |  |
| 2026-12-28 06:05:36 | Urawa (Nilwala Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-28 07:02:50 | Nawalapitiya (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-28 07:02:48 | Dunamale (Aththanagalu Oya) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-28 07:01:54 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-28 07:03:26 | Giriulla (Maha Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-28 06:01:16 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | -0.013 |  |
| 2026-12-28 07:02:54 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | -0.021 |  |
| 2026-12-28 07:01:21 | Peradeniya (Mahaweli Ganga) | 1.78 | 🟢 Normal | -0.061 |  |
| 2026-12-28 06:04:05 | Thawalama (Gin Ganga) | 1.86 | 🟢 Normal | -0.065 |  |
| 2026-12-28 06:04:04 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | -0.081 |  |
| 2026-12-28 07:02:54 | Rathnapura (Kalu Ganga) | 2.34 | 🟢 Normal | -0.109 |  |
| 2026-12-28 06:02:34 | Glencourse (Kelani Ganga) | 9.62 | 🟢 Normal | -0.110 |  |
| 2026-12-28 07:03:19 | Ellagawa (Kalu Ganga) | 6.20 | 🟢 Normal | -0.110 |  |
| 2026-12-28 07:03:20 | Magura (Kalu Ganga) | 3.75 | 🟢 Normal | -0.124 |  |
| 2026-12-28 06:26:02 | Panadugama (Nilwala Ganga) | 0.54 | 🟢 Normal | -9.796 |  |

## River Water Level Charts by Station

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)