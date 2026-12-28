# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_01:29:23-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,308 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **32** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 01:29:23 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-29 01:24:15 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:21:05 | Panadugama (Nilwala Ganga) | 3.09 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-29 01:13:36 | Thawalama (Gin Ganga) | 1.73 | 🟢 Normal | -0.017 |  |
| 2026-12-29 01:12:31 | Rathnapura (Kalu Ganga) | 1.46 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-29 01:12:15 | Kuda Oya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-29 01:11:18 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:10:24 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:09:41 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:06:46 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:06:11 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-29 01:05:59 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | -0.018 |  |
| 2026-12-29 01:05:58 | Ellagawa (Kalu Ganga) | 0.73 | 🟢 Normal | -59.600 |  |
| 2026-12-29 01:05:34 | Thaldena (Mahaweli Ganga) | 0.80 | 🟢 Normal | -0.037 |  |
| 2026-12-29 01:05:33 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:05:32 | Manampitiya (Mahaweli Ganga) | 1.94 | 🟢 Normal | -0.010 |  |
| 2026-12-29 01:04:48 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:04:30 | Badalgama (Maha Oya) | 2.23 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:04:14 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-29 01:04:01 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:02:31 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:02:12 | Magura (Kalu Ganga) | 2.19 | 🟢 Normal | -0.010 |  |
| 2026-12-29 01:02:08 | Padiyathalawa (Maduru Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:02:08 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | -0.030 |  |
| 2026-12-29 01:01:41 | Nakkala (Kumbukkan Oya) | 1.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 01:01:30 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-29 01:01:29 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | -0.052 |  |
| 2026-12-29 01:01:28 | Ellagawa (Kalu Ganga) | 5.20 | 🟢 Normal | -59.600 |  |
| 2026-12-29 01:01:17 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-29 01:01:12 | Peradeniya (Mahaweli Ganga) | 2.08 | 🟢 Normal | -0.050 |  |
| 2026-12-29 01:00:34 | Moragaswewa (Deduru Oya) | 0.65 | 🟢 Normal | -0.025 |  |
| 2026-12-29 01:00:15 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.23 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-29 01:21:05 | Panadugama (Nilwala Ganga) | 3.09 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-29 01:12:15 | Kuda Oya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-29 01:12:31 | Rathnapura (Kalu Ganga) | 1.46 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-29 01:01:30 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-29 01:01:41 | Nakkala (Kumbukkan Oya) | 1.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 01:29:23 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-29 01:00:15 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:04:48 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:24:15 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:10:24 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:02:31 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:02:08 | Padiyathalawa (Maduru Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:11:18 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-29 00:01:46 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:06:46 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-29 00:10:10 | Katharagama (Menik Ganga) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:04:30 | Badalgama (Maha Oya) | 2.23 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:05:33 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-28 17:01:00 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-29 00:03:14 | Urawa (Nilwala Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:04:01 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 01:05:32 | Manampitiya (Mahaweli Ganga) | 1.94 | 🟢 Normal | -0.010 |  |
| 2026-12-29 01:06:11 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-29 01:04:14 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-28 18:05:56 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.010 |  |
| 2026-12-29 01:02:12 | Magura (Kalu Ganga) | 2.19 | 🟢 Normal | -0.010 |  |
| 2026-12-29 01:13:36 | Thawalama (Gin Ganga) | 1.73 | 🟢 Normal | -0.017 |  |
| 2026-12-29 01:05:59 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | -0.018 |  |
| 2026-12-29 01:00:34 | Moragaswewa (Deduru Oya) | 0.65 | 🟢 Normal | -0.025 |  |
| 2026-12-29 01:02:08 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | -0.030 |  |
| 2026-12-29 00:00:16 | Thalgahagoda (Nilwala Ganga) | 0.53 | 🟢 Normal | -0.031 |  |
| 2026-12-29 01:05:34 | Thaldena (Mahaweli Ganga) | 0.80 | 🟢 Normal | -0.037 |  |
| 2026-12-29 00:11:58 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.50 | 🟢 Normal | -0.037 |  |
| 2026-12-29 01:01:12 | Peradeniya (Mahaweli Ganga) | 2.08 | 🟢 Normal | -0.050 |  |
| 2026-12-29 01:01:29 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | -0.052 |  |
| 2026-12-29 00:07:33 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.095 |  |
| 2026-12-29 00:03:31 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | -0.692 |  |
| 2026-12-29 01:05:58 | Ellagawa (Kalu Ganga) | 0.73 | 🟢 Normal | -59.600 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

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

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)