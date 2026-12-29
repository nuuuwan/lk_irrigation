# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_20:16:22-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,029 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 20:16:22 | Pitabeddara (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.008 |  |
| 2026-12-29 20:14:37 | Moragaswewa (Deduru Oya) | 0.44 | 🟢 Normal | -0.011 |  |
| 2026-12-29 20:12:48 | Rathnapura (Kalu Ganga) | 1.42 | 🟢 Normal | -0.027 |  |
| 2026-12-29 20:11:06 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 20:10:01 | Kithulgala (Kelani Ganga) | 1.89 | 🟢 Normal | -0.037 |  |
| 2026-12-29 20:09:10 | Panadugama (Nilwala Ganga) | 3.55 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-29 20:08:02 | Peradeniya (Mahaweli Ganga) | 2.26 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-29 20:07:24 | Glencourse (Kelani Ganga) | 9.49 | 🟢 Normal | 0.183 | 🔺 Rising |
| 2026-12-29 20:07:15 | Urawa (Nilwala Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-29 20:07:10 | Magura (Kalu Ganga) | 2.23 | 🟢 Normal | 0.117 | 🔺 Rising |
| 2026-12-29 20:06:58 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-29 20:06:57 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-29 20:06:30 | Dunamale (Aththanagalu Oya) | 1.16 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-29 20:06:21 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-29 20:06:12 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | -0.010 |  |
| 2026-12-29 20:05:49 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.058 |  |
| 2026-12-29 20:05:34 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 20:05:05 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 20:04:07 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-29 20:03:56 | Manampitiya (Mahaweli Ganga) | 2.02 | 🟢 Normal | -0.030 |  |
| 2026-12-29 20:03:47 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 20:03:47 | Nakkala (Kumbukkan Oya) | 1.56 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-29 20:03:30 | Deraniyagala (Kelani Ganga) | 0.95 | 🟢 Normal | 0.180 | 🔺 Rising |
| 2026-12-29 20:03:27 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 20:03:18 | Putupaula (Kalu Ganga) | 0.79 | 🟢 Normal | -0.020 |  |
| 2026-12-29 20:03:01 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-29 20:02:44 | Thaldena (Mahaweli Ganga) | 1.40 | 🟢 Normal | 0.158 | 🔺 Rising |
| 2026-12-29 20:02:24 | Kuda Oya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-29 20:02:16 | Hanwella (Kelani Ganga) | 0.88 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 20:02:13 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.199 | 🔺 Rising |
| 2026-12-29 20:02:11 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-29 20:01:51 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-29 20:01:44 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 20:01:30 | Thawalama (Gin Ganga) | 1.61 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-29 20:01:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | -0.078 |  |
| 2026-12-29 20:01:08 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 20:02:13 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.199 | 🔺 Rising |
| 2026-12-29 20:07:24 | Glencourse (Kelani Ganga) | 9.49 | 🟢 Normal | 0.183 | 🔺 Rising |
| 2026-12-29 20:03:30 | Deraniyagala (Kelani Ganga) | 0.95 | 🟢 Normal | 0.180 | 🔺 Rising |
| 2026-12-29 20:02:44 | Thaldena (Mahaweli Ganga) | 1.40 | 🟢 Normal | 0.158 | 🔺 Rising |
| 2026-12-29 20:07:10 | Magura (Kalu Ganga) | 2.23 | 🟢 Normal | 0.117 | 🔺 Rising |
| 2026-12-29 20:06:30 | Dunamale (Aththanagalu Oya) | 1.16 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-29 20:03:47 | Nakkala (Kumbukkan Oya) | 1.56 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-29 20:09:10 | Panadugama (Nilwala Ganga) | 3.55 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-29 20:08:02 | Peradeniya (Mahaweli Ganga) | 2.26 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-29 20:06:58 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-29 20:01:30 | Thawalama (Gin Ganga) | 1.61 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-29 20:04:07 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-29 20:06:21 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-29 20:06:57 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-29 18:01:37 | Galgamuwa (Mee Oya) | 0.84 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-29 20:02:16 | Hanwella (Kelani Ganga) | 0.88 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 20:01:08 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 20:03:27 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 20:05:05 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 20:03:01 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-29 20:03:47 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 20:01:44 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 20:01:51 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-29 20:11:06 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 18:07:48 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-29 20:07:15 | Urawa (Nilwala Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-29 20:02:24 | Kuda Oya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-29 20:05:34 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 20:16:22 | Pitabeddara (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.008 |  |
| 2026-12-29 20:06:12 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | -0.010 |  |
| 2026-12-29 20:02:11 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-29 20:14:37 | Moragaswewa (Deduru Oya) | 0.44 | 🟢 Normal | -0.011 |  |
| 2026-12-29 20:03:18 | Putupaula (Kalu Ganga) | 0.79 | 🟢 Normal | -0.020 |  |
| 2026-12-29 20:12:48 | Rathnapura (Kalu Ganga) | 1.42 | 🟢 Normal | -0.027 |  |
| 2026-12-29 20:03:56 | Manampitiya (Mahaweli Ganga) | 2.02 | 🟢 Normal | -0.030 |  |
| 2026-12-29 20:10:01 | Kithulgala (Kelani Ganga) | 1.89 | 🟢 Normal | -0.037 |  |
| 2026-12-29 18:00:13 | Weraganthota (Mahaweli Ganga) | -1.30 | 🟢 Normal | -0.040 |  |
| 2026-12-29 20:05:49 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.058 |  |
| 2026-12-29 20:01:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | -0.078 |  |

## River Water Level Charts by Station

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)