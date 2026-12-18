# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--18_17:18:47-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **346,069 measurements** from **39** stations.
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
| 2026-12-18 17:18:47 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | -0.008 |  |
| 2026-12-18 17:16:50 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-18 17:16:07 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | -0.018 |  |
| 2026-12-18 17:13:33 | Baddegama (Gin Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:11:35 | Dunamale (Aththanagalu Oya) | 1.22 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 17:11:06 | Magura (Kalu Ganga) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-18 17:10:28 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:09:58 | Peradeniya (Mahaweli Ganga) | 2.65 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-18 17:07:33 | Thalgahagoda (Nilwala Ganga) | 0.41 | 🟢 Normal | -0.058 |  |
| 2026-12-18 17:06:24 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:05:58 | Holombuwa (Kelani Ganga) | 0.66 | 🟢 Normal | -0.010 |  |
| 2026-12-18 17:05:45 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:05:14 | Glencourse (Kelani Ganga) | 9.75 | 🟢 Normal | -0.020 |  |
| 2026-12-18 17:04:49 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:04:41 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-18 17:04:36 | Rathnapura (Kalu Ganga) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:04:15 | Nakkala (Kumbukkan Oya) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-18 17:04:11 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:03:46 | Putupaula (Kalu Ganga) | 0.48 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-18 17:03:35 | Thaldena (Mahaweli Ganga) | 0.68 | 🟢 Normal | -0.010 |  |
| 2026-12-18 17:03:20 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:03:15 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | -0.010 |  |
| 2026-12-18 17:03:10 | Badalgama (Maha Oya) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:03:09 | Hanwella (Kelani Ganga) | 1.57 | 🟢 Normal | -0.020 |  |
| 2026-12-18 17:03:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.32 | 🟢 Normal | -0.077 |  |
| 2026-12-18 17:02:52 | Manampitiya (Mahaweli Ganga) | 2.31 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:02:35 | Giriulla (Maha Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:02:31 | Thanamalwila (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:02:31 | Ellagawa (Kalu Ganga) | 4.92 | 🟢 Normal | -0.010 |  |
| 2026-12-18 17:02:28 | Panadugama (Nilwala Ganga) | 3.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:02:27 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:02:16 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:02:13 | Horowpothana (Yan Oya) | 2.30 | 🟢 Normal | -0.010 |  |
| 2026-12-18 17:02:13 | Weraganthota (Mahaweli Ganga) | -1.14 | 🟢 Normal | 0.259 | 🔺 Rising |
| 2026-12-18 17:02:01 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-18 17:01:50 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:01:09 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:00:33 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-18 17:00:09 | Padiyathalawa (Maduru Oya) | 1.28 | 🟢 Normal | 0.064 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 17:02:13 | Weraganthota (Mahaweli Ganga) | -1.14 | 🟢 Normal | 0.259 | 🔺 Rising |
| 2026-12-18 17:09:58 | Peradeniya (Mahaweli Ganga) | 2.65 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-18 17:00:09 | Padiyathalawa (Maduru Oya) | 1.28 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-18 17:00:33 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-18 17:03:46 | Putupaula (Kalu Ganga) | 0.48 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-18 17:02:01 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-18 17:04:41 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-18 17:11:35 | Dunamale (Aththanagalu Oya) | 1.22 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 17:06:24 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:02:27 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:02:35 | Giriulla (Maha Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:01:50 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:05:45 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:13:33 | Baddegama (Gin Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:02:28 | Panadugama (Nilwala Ganga) | 3.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:10:28 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:03:20 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:02:16 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:03:10 | Badalgama (Maha Oya) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:02:52 | Manampitiya (Mahaweli Ganga) | 2.31 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:04:36 | Rathnapura (Kalu Ganga) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:04:11 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:04:49 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:01:09 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:02:31 | Thanamalwila (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-18 17:18:47 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | -0.008 |  |
| 2026-12-18 17:11:06 | Magura (Kalu Ganga) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-18 17:03:35 | Thaldena (Mahaweli Ganga) | 0.68 | 🟢 Normal | -0.010 |  |
| 2026-12-18 17:02:31 | Ellagawa (Kalu Ganga) | 4.92 | 🟢 Normal | -0.010 |  |
| 2026-12-18 17:03:15 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | -0.010 |  |
| 2026-12-18 17:04:15 | Nakkala (Kumbukkan Oya) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-18 17:02:13 | Horowpothana (Yan Oya) | 2.30 | 🟢 Normal | -0.010 |  |
| 2026-12-18 17:16:50 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-18 17:05:58 | Holombuwa (Kelani Ganga) | 0.66 | 🟢 Normal | -0.010 |  |
| 2026-12-18 17:16:07 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | -0.018 |  |
| 2026-12-18 17:05:14 | Glencourse (Kelani Ganga) | 9.75 | 🟢 Normal | -0.020 |  |
| 2026-12-18 17:03:09 | Hanwella (Kelani Ganga) | 1.57 | 🟢 Normal | -0.020 |  |
| 2026-12-18 17:07:33 | Thalgahagoda (Nilwala Ganga) | 0.41 | 🟢 Normal | -0.058 |  |
| 2026-12-18 17:03:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.32 | 🟢 Normal | -0.077 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)