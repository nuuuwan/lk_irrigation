# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_07:03:31-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,032 measurements** from **39** stations.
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
| 2026-12-24 07:03:31 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | -0.038 |  |
| 2026-12-24 07:03:14 | Thanthirimale (Malwathu Oya) | 1.20 | 🟢 Normal | -0.008 |  |
| 2026-12-24 07:03:08 | Hanwella (Kelani Ganga) | 0.96 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-24 07:03:05 | Glencourse (Kelani Ganga) | 9.12 | 🟢 Normal | -0.050 |  |
| 2026-12-24 07:03:04 | Katharagama (Menik Ganga) | 0.51 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-24 07:02:57 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | -0.011 |  |
| 2026-12-24 07:02:52 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 07:02:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.28 | 🟢 Normal | 0.177 | 🔺 Rising |
| 2026-12-24 07:02:45 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-24 07:02:36 | Weraganthota (Mahaweli Ganga) | -1.56 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-24 07:02:09 | Manampitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | -0.020 |  |
| 2026-12-24 07:01:59 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-24 07:01:47 | Pitabeddara (Nilwala Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-24 07:01:38 | Thalgahagoda (Nilwala Ganga) | 0.90 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-24 07:01:07 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-24 07:01:05 | Moragaswewa (Deduru Oya) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-24 07:00:34 | Padiyathalawa (Maduru Oya) | 1.12 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-24 06:31:41 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-24 06:26:43 | Panadugama (Nilwala Ganga) | 4.07 | 🟢 Normal | 0.015 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 06:22:34 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | 3.600 | 🔺 Rising |
| 2026-12-24 07:02:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.28 | 🟢 Normal | 0.177 | 🔺 Rising |
| 2026-12-24 07:00:34 | Padiyathalawa (Maduru Oya) | 1.12 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-24 07:01:38 | Thalgahagoda (Nilwala Ganga) | 0.90 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-24 07:02:36 | Weraganthota (Mahaweli Ganga) | -1.56 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-24 07:03:04 | Katharagama (Menik Ganga) | 0.51 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-24 07:02:45 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-24 07:03:08 | Hanwella (Kelani Ganga) | 0.96 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-24 06:01:33 | Nakkala (Kumbukkan Oya) | 1.08 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-24 06:04:56 | Peradeniya (Mahaweli Ganga) | 2.01 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-24 06:26:43 | Panadugama (Nilwala Ganga) | 4.07 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-24 06:06:12 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-24 06:12:31 | Ellagawa (Kalu Ganga) | 4.70 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-24 06:03:20 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 06:08:59 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-24 07:01:05 | Moragaswewa (Deduru Oya) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-24 06:01:53 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-24 06:09:09 | Horowpothana (Yan Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-24 07:01:07 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-24 07:01:47 | Pitabeddara (Nilwala Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-24 06:12:47 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-24 06:06:34 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-24 06:10:11 | Thaldena (Mahaweli Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-24 06:04:43 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-24 06:04:08 | Holombuwa (Kelani Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-24 07:02:52 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 06:07:27 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 07:03:14 | Thanthirimale (Malwathu Oya) | 1.20 | 🟢 Normal | -0.008 |  |
| 2026-12-24 06:03:07 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-24 07:01:59 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-24 06:02:21 | Dunamale (Aththanagalu Oya) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-24 07:02:57 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | -0.011 |  |
| 2026-12-24 07:02:09 | Manampitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | -0.020 |  |
| 2026-12-24 06:06:52 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | -0.032 |  |
| 2026-12-24 07:03:31 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | -0.038 |  |
| 2026-12-24 07:03:05 | Glencourse (Kelani Ganga) | 9.12 | 🟢 Normal | -0.050 |  |
| 2026-12-24 06:04:35 | Putupaula (Kalu Ganga) | 0.34 | 🟢 Normal | -0.084 |  |
| 2026-12-24 06:11:39 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.088 |  |
| 2026-12-24 06:00:33 | Magura (Kalu Ganga) | 2.81 | 🟢 Normal | -0.217 |  |

## River Water Level Charts by Station

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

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

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)