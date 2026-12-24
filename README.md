# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_17:03:03-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,429 measurements** from **39** stations.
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
| 2026-12-24 17:03:03 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:02:55 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.148 |  |
| 2026-12-24 17:02:49 | Ellagawa (Kalu Ganga) | 4.66 | 🟢 Normal | -0.020 |  |
| 2026-12-24 17:02:46 | Moragaswewa (Deduru Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:02:42 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:02:42 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:02:39 | Putupaula (Kalu Ganga) | 0.61 | 🟢 Normal | -0.071 |  |
| 2026-12-24 17:02:37 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.020 |  |
| 2026-12-24 17:02:26 | Magura (Kalu Ganga) | 1.74 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-24 17:02:21 | Thanthirimale (Malwathu Oya) | 1.13 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 17:02:08 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-24 17:02:05 | Siyambalanduwa (Heda Oya) | 0.80 | 🟢 Normal | -0.020 |  |
| 2026-12-24 17:01:43 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:01:39 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 17:01:10 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 17:00:38 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.014 | 🔺 Rising |
| 2026-12-24 17:00:11 | Nakkala (Kumbukkan Oya) | 1.38 | 🟢 Normal | -0.071 |  |
| 2026-12-24 16:34:51 | Pitabeddara (Nilwala Ganga) | 1.22 | 🟢 Normal | -0.051 |  |
| 2026-12-24 16:31:31 | Baddegama (Gin Ganga) | 1.68 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 16:03:33 | Manampitiya (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.232 | 🔺 Rising |
| 2026-12-24 16:03:17 | Weraganthota (Mahaweli Ganga) | -1.26 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-24 17:02:26 | Magura (Kalu Ganga) | 1.74 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-24 17:02:21 | Thanthirimale (Malwathu Oya) | 1.13 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 17:00:38 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.014 | 🔺 Rising |
| 2026-12-24 16:05:44 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-24 16:03:17 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-24 17:02:08 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-24 17:01:10 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 17:01:39 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 17:02:46 | Moragaswewa (Deduru Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-24 16:02:48 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:02:42 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:03:03 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 16:02:42 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:02:42 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-24 16:31:31 | Baddegama (Gin Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-24 16:01:03 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-24 16:07:44 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:01:43 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-24 16:15:10 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-24 16:09:16 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-24 16:05:05 | Glencourse (Kelani Ganga) | 9.16 | 🟢 Normal | -0.010 |  |
| 2026-12-24 16:02:14 | Rathnapura (Kalu Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-24 16:02:31 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | -0.010 |  |
| 2026-12-24 16:09:42 | Thalgahagoda (Nilwala Ganga) | 0.78 | 🟢 Normal | -0.020 |  |
| 2026-12-24 17:02:37 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.020 |  |
| 2026-12-24 17:02:05 | Siyambalanduwa (Heda Oya) | 0.80 | 🟢 Normal | -0.020 |  |
| 2026-12-24 17:02:49 | Ellagawa (Kalu Ganga) | 4.66 | 🟢 Normal | -0.020 |  |
| 2026-12-24 16:06:33 | Thaldena (Mahaweli Ganga) | 0.85 | 🟢 Normal | -0.028 |  |
| 2026-12-24 16:34:51 | Pitabeddara (Nilwala Ganga) | 1.22 | 🟢 Normal | -0.051 |  |
| 2026-12-24 17:02:39 | Putupaula (Kalu Ganga) | 0.61 | 🟢 Normal | -0.071 |  |
| 2026-12-24 17:00:11 | Nakkala (Kumbukkan Oya) | 1.38 | 🟢 Normal | -0.071 |  |
| 2026-12-24 16:03:50 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.098 |  |
| 2026-12-24 16:02:32 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.111 |  |
| 2026-12-24 16:03:37 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | -0.114 |  |
| 2026-12-24 16:03:00 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.83 | 🟢 Normal | -0.130 |  |
| 2026-12-24 17:02:55 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.148 |  |
| 2026-12-24 16:08:16 | Panadugama (Nilwala Ganga) | 3.50 | 🟢 Normal | -0.173 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)