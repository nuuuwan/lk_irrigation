# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_09:17:38-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,133 measurements** from **39** stations.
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
| 2026-12-24 09:17:38 | Padiyathalawa (Maduru Oya) | 1.89 | 🟢 Normal | 0.539 | 🔺 Rising |
| 2026-12-24 09:14:50 | Siyambalanduwa (Heda Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:14:46 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.012 |  |
| 2026-12-24 09:08:38 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-24 09:08:12 | Glencourse (Kelani Ganga) | 9.12 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:08:03 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:07:20 | Ellagawa (Kalu Ganga) | 4.72 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-24 09:06:18 | Rathnapura (Kalu Ganga) | 1.19 | 🟢 Normal | -0.034 |  |
| 2026-12-24 09:06:13 | Pitabeddara (Nilwala Ganga) | 1.53 | 🟢 Normal | -0.029 |  |
| 2026-12-24 09:06:13 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | -0.010 |  |
| 2026-12-24 09:05:58 | Thaldena (Mahaweli Ganga) | 0.73 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-24 09:05:40 | Peradeniya (Mahaweli Ganga) | 2.15 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-24 09:05:38 | Dunamale (Aththanagalu Oya) | 0.95 | 🟢 Normal | -0.012 |  |
| 2026-12-24 09:05:35 | Thalgahagoda (Nilwala Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:05:33 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:05:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.31 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-24 09:04:14 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:04:09 | Magura (Kalu Ganga) | 2.41 | 🟢 Normal | -0.117 |  |
| 2026-12-24 09:03:34 | Thanthirimale (Malwathu Oya) | 1.16 | 🟢 Normal | -0.022 |  |
| 2026-12-24 09:03:19 | Katharagama (Menik Ganga) | 0.50 | 🟢 Normal | -0.010 |  |
| 2026-12-24 09:03:13 | Thawalama (Gin Ganga) | 1.89 | 🟢 Normal | -0.070 |  |
| 2026-12-24 09:03:02 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:03:01 | Manampitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:02:59 | Hanwella (Kelani Ganga) | 0.92 | 🟢 Normal | -0.020 |  |
| 2026-12-24 09:02:56 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 09:02:55 | Panadugama (Nilwala Ganga) | 4.01 | 🟢 Normal | -0.060 |  |
| 2026-12-24 09:02:29 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | -0.080 |  |
| 2026-12-24 09:02:27 | Weraganthota (Mahaweli Ganga) | -1.46 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-24 09:02:21 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.040 |  |
| 2026-12-24 09:02:18 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:02:06 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-24 09:01:50 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:01:46 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:01:31 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:01:11 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:00:36 | Moragaswewa (Deduru Oya) | 0.51 | 🟢 Normal | -0.010 |  |
| 2026-12-24 09:00:19 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:00:18 | Nagalagam Street (Kelani Ganga) | 0.18 | 🟢 Normal | -0.017 |  |
| 2026-12-24 09:00:13 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 09:17:38 | Padiyathalawa (Maduru Oya) | 1.89 | 🟢 Normal | 0.539 | 🔺 Rising |
| 2026-12-24 09:05:40 | Peradeniya (Mahaweli Ganga) | 2.15 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-24 09:02:27 | Weraganthota (Mahaweli Ganga) | -1.46 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-24 09:08:38 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-24 09:05:58 | Thaldena (Mahaweli Ganga) | 0.73 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-24 09:05:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.31 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-24 09:02:56 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 09:07:20 | Ellagawa (Kalu Ganga) | 4.72 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-24 09:03:02 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:00:19 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:01:31 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:01:46 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:01:50 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:02:18 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:01:11 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:08:12 | Glencourse (Kelani Ganga) | 9.12 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:04:14 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:14:50 | Siyambalanduwa (Heda Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:08:03 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:03:01 | Manampitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:05:35 | Thalgahagoda (Nilwala Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:00:13 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:05:33 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 09:00:36 | Moragaswewa (Deduru Oya) | 0.51 | 🟢 Normal | -0.010 |  |
| 2026-12-24 09:03:19 | Katharagama (Menik Ganga) | 0.50 | 🟢 Normal | -0.010 |  |
| 2026-12-24 09:06:13 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | -0.010 |  |
| 2026-12-24 09:02:06 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-24 09:05:38 | Dunamale (Aththanagalu Oya) | 0.95 | 🟢 Normal | -0.012 |  |
| 2026-12-24 09:14:46 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.012 |  |
| 2026-12-24 09:00:18 | Nagalagam Street (Kelani Ganga) | 0.18 | 🟢 Normal | -0.017 |  |
| 2026-12-24 09:02:59 | Hanwella (Kelani Ganga) | 0.92 | 🟢 Normal | -0.020 |  |
| 2026-12-24 09:03:34 | Thanthirimale (Malwathu Oya) | 1.16 | 🟢 Normal | -0.022 |  |
| 2026-12-24 09:06:13 | Pitabeddara (Nilwala Ganga) | 1.53 | 🟢 Normal | -0.029 |  |
| 2026-12-24 09:06:18 | Rathnapura (Kalu Ganga) | 1.19 | 🟢 Normal | -0.034 |  |
| 2026-12-24 09:02:21 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.040 |  |
| 2026-12-24 09:02:55 | Panadugama (Nilwala Ganga) | 4.01 | 🟢 Normal | -0.060 |  |
| 2026-12-24 09:03:13 | Thawalama (Gin Ganga) | 1.89 | 🟢 Normal | -0.070 |  |
| 2026-12-24 09:02:29 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | -0.080 |  |
| 2026-12-24 09:04:09 | Magura (Kalu Ganga) | 2.41 | 🟢 Normal | -0.117 |  |

## River Water Level Charts by Station

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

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

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)