# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--17_16:02:57-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **345,102 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **20** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 16:02:57 | Hanwella (Kelani Ganga) | 1.83 | 🟢 Normal | -0.030 |  |
| 2026-12-17 16:02:49 | Padiyathalawa (Maduru Oya) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-17 16:02:43 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-17 16:02:31 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | -0.041 |  |
| 2026-12-17 16:02:31 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.374 | 🔺 Rising |
| 2026-12-17 16:02:28 | Magura (Kalu Ganga) | 1.48 | 🟢 Normal | -0.010 |  |
| 2026-12-17 16:02:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.41 | 🟢 Normal | -0.080 |  |
| 2026-12-17 16:02:23 | Giriulla (Maha Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-17 16:02:23 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 16:02:19 | Moragaswewa (Deduru Oya) | 1.37 | 🟢 Normal | -0.040 |  |
| 2026-12-17 16:02:16 | Nakkala (Kumbukkan Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-17 16:02:15 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | -0.020 |  |
| 2026-12-17 16:01:58 | Rathnapura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.011 |  |
| 2026-12-17 16:01:48 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 16:01:41 | Glencourse (Kelani Ganga) | 9.94 | 🟢 Normal | -0.031 |  |
| 2026-12-17 16:01:31 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-17 16:01:26 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-17 16:01:13 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | -0.021 |  |
| 2026-12-17 16:00:31 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | -0.011 |  |
| 2026-12-17 15:25:54 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.008 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 16:02:31 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.374 | 🔺 Rising |
| 2026-12-17 15:12:51 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-17 16:02:43 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-17 15:25:54 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-17 16:01:31 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-17 15:01:46 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 16:02:23 | Giriulla (Maha Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-17 15:03:18 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-17 15:02:52 | Pitabeddara (Nilwala Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-17 15:08:08 | Panadugama (Nilwala Ganga) | 3.37 | 🟢 Normal | 0.000 |  |
| 2026-12-17 15:07:04 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-17 15:00:26 | Siyambalanduwa (Heda Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-17 15:02:10 | Katharagama (Menik Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-17 15:06:14 | Badalgama (Maha Oya) | 2.80 | 🟢 Normal | 0.000 |  |
| 2026-12-17 15:03:08 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-17 16:02:23 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 15:06:35 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-17 16:01:48 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 16:01:26 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-17 15:06:50 | Holombuwa (Kelani Ganga) | 0.68 | 🟢 Normal | -0.010 |  |
| 2026-12-17 16:02:16 | Nakkala (Kumbukkan Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-17 16:02:28 | Magura (Kalu Ganga) | 1.48 | 🟢 Normal | -0.010 |  |
| 2026-12-17 16:02:49 | Padiyathalawa (Maduru Oya) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-17 15:02:31 | Peradeniya (Mahaweli Ganga) | 2.67 | 🟢 Normal | -0.011 |  |
| 2026-12-17 16:00:31 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | -0.011 |  |
| 2026-12-17 15:03:09 | Norwood (Kelani Ganga) | 0.77 | 🟢 Normal | -0.011 |  |
| 2026-12-17 16:01:58 | Rathnapura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.011 |  |
| 2026-12-17 16:02:15 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | -0.020 |  |
| 2026-12-17 16:01:13 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | -0.021 |  |
| 2026-12-17 15:05:20 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | -0.023 |  |
| 2026-12-17 16:02:57 | Hanwella (Kelani Ganga) | 1.83 | 🟢 Normal | -0.030 |  |
| 2026-12-17 16:01:41 | Glencourse (Kelani Ganga) | 9.94 | 🟢 Normal | -0.031 |  |
| 2026-12-17 15:06:26 | Dunamale (Aththanagalu Oya) | 1.92 | 🟢 Normal | -0.034 |  |
| 2026-12-17 15:08:41 | Baddegama (Gin Ganga) | 1.35 | 🟢 Normal | -0.040 |  |
| 2026-12-17 16:02:19 | Moragaswewa (Deduru Oya) | 1.37 | 🟢 Normal | -0.040 |  |
| 2026-12-17 16:02:31 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | -0.041 |  |
| 2026-12-17 15:00:35 | Manampitiya (Mahaweli Ganga) | 2.64 | 🟢 Normal | -0.062 |  |
| 2026-12-17 15:00:16 | Weraganthota (Mahaweli Ganga) | -1.26 | 🟢 Normal | -0.062 |  |
| 2026-12-17 16:02:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.41 | 🟢 Normal | -0.080 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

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

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)