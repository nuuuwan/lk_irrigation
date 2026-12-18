# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--18_15:10:43-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **345,991 measurements** from **39** stations.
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
| 2026-12-18 15:10:43 | Rathnapura (Kalu Ganga) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:09:26 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-18 15:08:57 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:07:58 | Holombuwa (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:06:48 | Manampitiya (Mahaweli Ganga) | 2.34 | 🟢 Normal | -0.018 |  |
| 2026-12-18 15:06:25 | Thanamalwila (Kirindi Oya) | 1.05 | 🟢 Normal | -0.009 |  |
| 2026-12-18 15:06:16 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:06:07 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:05:34 | Glencourse (Kelani Ganga) | 9.80 | 🟢 Normal | -0.061 |  |
| 2026-12-18 15:05:19 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | -0.011 |  |
| 2026-12-18 15:05:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.37 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-18 15:05:09 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-18 15:04:50 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 15:04:49 | Weraganthota (Mahaweli Ganga) | -1.37 | 🟢 Normal | -0.090 |  |
| 2026-12-18 15:04:26 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-18 15:04:19 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-12-18 15:04:14 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:04:01 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | -0.010 |  |
| 2026-12-18 15:03:30 | Baddegama (Gin Ganga) | 1.05 | 🟢 Normal | -0.029 |  |
| 2026-12-18 15:03:27 | Dunamale (Aththanagalu Oya) | 1.21 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-18 15:03:09 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:02:57 | Hanwella (Kelani Ganga) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-18 15:02:55 | Magura (Kalu Ganga) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:02:49 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:02:49 | Thanthirimale (Malwathu Oya) | 2.09 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:02:43 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | -18.000 |  |
| 2026-12-18 15:02:41 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | -18.000 |  |
| 2026-12-18 15:02:40 | Giriulla (Maha Oya) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-18 15:02:38 | Peradeniya (Mahaweli Ganga) | 2.49 | 🟢 Normal | -0.011 |  |
| 2026-12-18 15:02:32 | Badalgama (Maha Oya) | 2.69 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:02:20 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 15:02:18 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:02:16 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:01:42 | Nakkala (Kumbukkan Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-18 15:01:31 | Thaldena (Mahaweli Ganga) | 0.70 | 🟢 Normal | -0.020 |  |
| 2026-12-18 15:01:24 | Panadugama (Nilwala Ganga) | 3.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:01:17 | Ellagawa (Kalu Ganga) | 4.94 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:01:08 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:01:02 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 15:00:45 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | -0.012 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 15:09:26 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-18 15:05:09 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-18 15:05:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.37 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-18 15:03:27 | Dunamale (Aththanagalu Oya) | 1.21 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-18 15:02:20 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 15:04:50 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 15:01:02 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 15:02:16 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:06:07 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:02:55 | Magura (Kalu Ganga) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:03:09 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:01:17 | Ellagawa (Kalu Ganga) | 4.94 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:01:24 | Panadugama (Nilwala Ganga) | 3.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:02:18 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:02:49 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:04:14 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:02:32 | Badalgama (Maha Oya) | 2.69 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:07:58 | Holombuwa (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:10:43 | Rathnapura (Kalu Ganga) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:02:49 | Thanthirimale (Malwathu Oya) | 2.09 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:08:57 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:06:16 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:01:08 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 15:06:25 | Thanamalwila (Kirindi Oya) | 1.05 | 🟢 Normal | -0.009 |  |
| 2026-12-18 15:04:19 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-12-18 15:02:40 | Giriulla (Maha Oya) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-18 15:01:42 | Nakkala (Kumbukkan Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-18 15:04:26 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-18 15:02:57 | Hanwella (Kelani Ganga) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-18 15:04:01 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | -0.010 |  |
| 2026-12-18 15:05:19 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | -0.011 |  |
| 2026-12-18 15:02:38 | Peradeniya (Mahaweli Ganga) | 2.49 | 🟢 Normal | -0.011 |  |
| 2026-12-18 15:00:45 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | -0.012 |  |
| 2026-12-18 15:06:48 | Manampitiya (Mahaweli Ganga) | 2.34 | 🟢 Normal | -0.018 |  |
| 2026-12-18 15:01:31 | Thaldena (Mahaweli Ganga) | 0.70 | 🟢 Normal | -0.020 |  |
| 2026-12-18 15:03:30 | Baddegama (Gin Ganga) | 1.05 | 🟢 Normal | -0.029 |  |
| 2026-12-18 15:05:34 | Glencourse (Kelani Ganga) | 9.80 | 🟢 Normal | -0.061 |  |
| 2026-12-18 15:04:49 | Weraganthota (Mahaweli Ganga) | -1.37 | 🟢 Normal | -0.090 |  |
| 2026-12-18 15:02:43 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | -18.000 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)