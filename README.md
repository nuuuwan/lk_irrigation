# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_01:31:51-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,201 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **28** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 01:31:51 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | 0.143 | 🔺 Rising |
| 2026-12-30 01:21:03 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-30 01:17:33 | Pitabeddara (Nilwala Ganga) | 0.81 | 🟢 Normal | -0.008 |  |
| 2026-12-30 01:10:00 | Holombuwa (Kelani Ganga) | 0.92 | 🟢 Normal | 0.355 | 🔺 Rising |
| 2026-12-30 01:09:53 | Baddegama (Gin Ganga) | 1.59 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-30 01:08:16 | Moraketiya (Walawe Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-30 01:07:52 | Katharagama (Menik Ganga) | 0.24 | 🟢 Normal | -0.010 |  |
| 2026-12-30 01:07:33 | Moraketiya (Walawe Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-30 01:06:28 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | -0.051 |  |
| 2026-12-30 01:06:00 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-30 01:05:44 | Padiyathalawa (Maduru Oya) | 1.08 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-30 01:05:41 | Siyambalanduwa (Heda Oya) | 4.20 | 🟢 Normal | -0.020 |  |
| 2026-12-30 01:04:57 | Dunamale (Aththanagalu Oya) | 1.92 | 🟢 Normal | 0.222 | 🔺 Rising |
| 2026-12-30 01:04:46 | Deraniyagala (Kelani Ganga) | 0.90 | 🟢 Normal | -0.030 |  |
| 2026-12-30 01:04:28 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-30 01:04:09 | Urawa (Nilwala Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 01:04:08 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-30 01:03:44 | Thaldena (Mahaweli Ganga) | 2.23 | 🟢 Normal | 0.394 | 🔺 Rising |
| 2026-12-30 01:03:08 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.120 | 🔺 Rising |
| 2026-12-30 01:03:04 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.30 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-30 01:02:25 | Glencourse (Kelani Ganga) | 10.92 | 🟢 Normal | 0.527 | 🔺 Rising |
| 2026-12-30 01:02:07 | Kuda Oya (Kirindi Oya) | 1.85 | 🟢 Normal | 0.328 | 🔺 Rising |
| 2026-12-30 01:01:28 | Rathnapura (Kalu Ganga) | 1.41 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-30 01:01:18 | Nakkala (Kumbukkan Oya) | 2.60 | 🟢 Normal | -0.331 |  |
| 2026-12-30 01:01:18 | Hanwella (Kelani Ganga) | 1.15 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-30 01:01:15 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-30 01:01:03 | Manampitiya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-30 01:00:47 | Horowpothana (Yan Oya) | 2.57 | 🟢 Normal | 0.020 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 01:02:25 | Glencourse (Kelani Ganga) | 10.92 | 🟢 Normal | 0.527 | 🔺 Rising |
| 2026-12-30 01:03:44 | Thaldena (Mahaweli Ganga) | 2.23 | 🟢 Normal | 0.394 | 🔺 Rising |
| 2026-12-30 01:10:00 | Holombuwa (Kelani Ganga) | 0.92 | 🟢 Normal | 0.355 | 🔺 Rising |
| 2026-12-30 01:02:07 | Kuda Oya (Kirindi Oya) | 1.85 | 🟢 Normal | 0.328 | 🔺 Rising |
| 2026-12-30 01:04:57 | Dunamale (Aththanagalu Oya) | 1.92 | 🟢 Normal | 0.222 | 🔺 Rising |
| 2026-12-30 01:31:51 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | 0.143 | 🔺 Rising |
| 2026-12-30 01:03:08 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.120 | 🔺 Rising |
| 2026-12-30 01:01:18 | Hanwella (Kelani Ganga) | 1.15 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-30 00:00:47 | Moragaswewa (Deduru Oya) | 0.58 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-30 01:04:28 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-30 01:01:28 | Rathnapura (Kalu Ganga) | 1.41 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-30 00:09:55 | Nawalapitiya (Mahaweli Ganga) | 1.50 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-30 01:03:04 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.30 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-30 01:01:15 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-30 00:06:31 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 01:00:47 | Horowpothana (Yan Oya) | 2.57 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 01:05:44 | Padiyathalawa (Maduru Oya) | 1.08 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-30 01:09:53 | Baddegama (Gin Ganga) | 1.59 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-29 18:01:37 | Galgamuwa (Mee Oya) | 0.84 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 00:05:40 | Thawalama (Gin Ganga) | 1.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 23:02:08 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-30 01:04:08 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-30 01:21:03 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-30 01:08:16 | Moraketiya (Walawe Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-30 01:06:00 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-30 01:01:03 | Manampitiya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 18:07:48 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-30 01:04:09 | Urawa (Nilwala Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 01:17:33 | Pitabeddara (Nilwala Ganga) | 0.81 | 🟢 Normal | -0.008 |  |
| 2026-12-30 01:07:52 | Katharagama (Menik Ganga) | 0.24 | 🟢 Normal | -0.010 |  |
| 2026-12-30 01:05:41 | Siyambalanduwa (Heda Oya) | 4.20 | 🟢 Normal | -0.020 |  |
| 2026-12-30 01:04:46 | Deraniyagala (Kelani Ganga) | 0.90 | 🟢 Normal | -0.030 |  |
| 2026-12-30 00:02:17 | Panadugama (Nilwala Ganga) | 3.58 | 🟢 Normal | -0.036 |  |
| 2026-12-29 18:00:13 | Weraganthota (Mahaweli Ganga) | -1.30 | 🟢 Normal | -0.040 |  |
| 2026-12-30 01:06:28 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | -0.051 |  |
| 2026-12-30 00:02:23 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.058 |  |
| 2026-12-30 00:03:20 | Wellawaya (Kirindi Oya) | 1.91 | 🟢 Normal | -0.296 |  |
| 2026-12-30 01:01:18 | Nakkala (Kumbukkan Oya) | 2.60 | 🟢 Normal | -0.331 |  |
| 2026-12-30 00:02:44 | Magura (Kalu Ganga) | 2.10 | 🟢 Normal | -72.000 |  |

## River Water Level Charts by Station

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)