# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_04:33:38-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,407 measurements** from **39** stations.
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
| 2026-12-29 04:33:38 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | -0.008 |  |
| 2026-12-29 04:33:34 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-29 04:27:42 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:16:00 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | -0.022 |  |
| 2026-12-29 04:15:21 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:13:04 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | -0.009 |  |
| 2026-12-29 04:12:45 | Katharagama (Menik Ganga) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:11:23 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:10:02 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.149 | 🔺 Rising |
| 2026-12-29 04:09:34 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-29 04:06:40 | Glencourse (Kelani Ganga) | 9.23 | 🟢 Normal | -0.019 |  |
| 2026-12-29 04:06:37 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:06:37 | Dunamale (Aththanagalu Oya) | 0.87 | 🟢 Normal | -0.019 |  |
| 2026-12-29 04:06:22 | Rathnapura (Kalu Ganga) | 1.58 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-29 04:06:18 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:05:35 | Peradeniya (Mahaweli Ganga) | 1.95 | 🟢 Normal | -0.031 |  |
| 2026-12-29 04:05:22 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:04:51 | Putupaula (Kalu Ganga) | 0.85 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-29 04:04:37 | Urawa (Nilwala Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:03:40 | Magura (Kalu Ganga) | 2.13 | 🟢 Normal | -0.036 |  |
| 2026-12-29 04:03:23 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | -0.019 |  |
| 2026-12-29 04:03:20 | Moragaswewa (Deduru Oya) | 0.63 | 🟢 Normal | -0.010 |  |
| 2026-12-29 04:03:13 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:02:28 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:02:00 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-29 04:01:41 | Manampitiya (Mahaweli Ganga) | 1.92 | 🟢 Normal | 0.683 | 🔺 Rising |
| 2026-12-29 04:01:09 | Ellagawa (Kalu Ganga) | 5.11 | 🟢 Normal | -0.020 |  |
| 2026-12-29 04:00:51 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:00:50 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:00:48 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | -0.010 |  |
| 2026-12-29 04:00:31 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:00:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.40 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 04:01:41 | Manampitiya (Mahaweli Ganga) | 1.92 | 🟢 Normal | 0.683 | 🔺 Rising |
| 2026-12-29 04:10:02 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.149 | 🔺 Rising |
| 2026-12-28 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.23 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-29 04:06:22 | Rathnapura (Kalu Ganga) | 1.58 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-29 04:02:00 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-29 04:04:51 | Putupaula (Kalu Ganga) | 0.85 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-29 03:09:18 | Panadugama (Nilwala Ganga) | 3.15 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-29 04:09:34 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-29 04:33:34 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-29 03:11:09 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-29 03:02:59 | Padiyathalawa (Maduru Oya) | 1.28 | 🟢 Normal | 0.005 |  |
| 2026-12-29 04:00:51 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:02:28 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:00:31 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:27:42 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:03:13 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:05:22 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:06:18 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:06:37 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:15:21 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:12:45 | Katharagama (Menik Ganga) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:05:28 | Badalgama (Maha Oya) | 2.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 17:01:00 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:04:37 | Urawa (Nilwala Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:11:23 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-29 02:06:29 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:33:38 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | -0.008 |  |
| 2026-12-29 04:13:04 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | -0.009 |  |
| 2026-12-29 04:03:20 | Moragaswewa (Deduru Oya) | 0.63 | 🟢 Normal | -0.010 |  |
| 2026-12-28 18:05:56 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.010 |  |
| 2026-12-29 04:00:48 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | -0.010 |  |
| 2026-12-29 04:00:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.40 | 🟢 Normal | -0.010 |  |
| 2026-12-29 04:06:37 | Dunamale (Aththanagalu Oya) | 0.87 | 🟢 Normal | -0.019 |  |
| 2026-12-29 04:03:23 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | -0.019 |  |
| 2026-12-29 04:06:40 | Glencourse (Kelani Ganga) | 9.23 | 🟢 Normal | -0.019 |  |
| 2026-12-29 04:01:09 | Ellagawa (Kalu Ganga) | 5.11 | 🟢 Normal | -0.020 |  |
| 2026-12-29 04:16:00 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | -0.022 |  |
| 2026-12-29 04:05:35 | Peradeniya (Mahaweli Ganga) | 1.95 | 🟢 Normal | -0.031 |  |
| 2026-12-29 04:03:40 | Magura (Kalu Ganga) | 2.13 | 🟢 Normal | -0.036 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)