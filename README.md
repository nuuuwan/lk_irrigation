# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_20:09:45-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,134 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 20:09:45 | Peradeniya (Mahaweli Ganga) | 1.86 | 🟢 Normal | 0.225 | 🔺 Rising |
| 2026-12-28 20:09:20 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:09:06 | Padiyathalawa (Maduru Oya) | 1.14 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-28 20:08:01 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.088 |  |
| 2026-12-28 20:07:35 | Urawa (Nilwala Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:06:15 | Baddegama (Gin Ganga) | 1.46 | 🟢 Normal | -0.029 |  |
| 2026-12-28 20:05:48 | Panadugama (Nilwala Ganga) | 2.97 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 20:05:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.65 | 🟢 Normal | -0.088 |  |
| 2026-12-28 20:05:43 | Thaldena (Mahaweli Ganga) | 0.89 | 🟢 Normal | -0.020 |  |
| 2026-12-28 20:05:19 | Putupaula (Kalu Ganga) | 1.03 | 🟢 Normal | -0.039 |  |
| 2026-12-28 20:04:54 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-28 20:04:44 | Hanwella (Kelani Ganga) | 0.90 | 🟢 Normal | -0.010 |  |
| 2026-12-28 20:04:42 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:04:33 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:04:07 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:03:58 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:03:43 | Badalgama (Maha Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:03:27 | Ellagawa (Kalu Ganga) | 5.36 | 🟢 Normal | -0.049 |  |
| 2026-12-28 20:03:19 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:03:19 | Thawalama (Gin Ganga) | 1.68 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-28 20:03:18 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | -0.218 |  |
| 2026-12-28 20:03:06 | Magura (Kalu Ganga) | 2.28 | 🟢 Normal | -0.021 |  |
| 2026-12-28 20:03:02 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-28 20:03:01 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-28 20:02:24 | Giriulla (Maha Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:02:09 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:01:54 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:01:46 | Glencourse (Kelani Ganga) | 9.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:01:42 | Manampitiya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:01:35 | Siyambalanduwa (Heda Oya) | 1.29 | 🟢 Normal | -0.030 |  |
| 2026-12-28 20:01:28 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:01:16 | Rathnapura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.011 |  |
| 2026-12-28 20:01:15 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-28 20:01:08 | Dunamale (Aththanagalu Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:00:58 | Moragaswewa (Deduru Oya) | 0.76 | 🟢 Normal | -0.034 |  |
| 2026-12-28 20:00:35 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:00:31 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 20:09:45 | Peradeniya (Mahaweli Ganga) | 1.86 | 🟢 Normal | 0.225 | 🔺 Rising |
| 2026-12-28 20:03:19 | Thawalama (Gin Ganga) | 1.68 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-28 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.23 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-28 20:09:06 | Padiyathalawa (Maduru Oya) | 1.14 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-28 20:04:54 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-28 20:03:01 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-28 20:03:02 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-28 20:05:48 | Panadugama (Nilwala Ganga) | 2.97 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 20:09:20 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:01:54 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:00:31 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:04:42 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:02:24 | Giriulla (Maha Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:03:58 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:01:46 | Glencourse (Kelani Ganga) | 9.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:02:09 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:01:08 | Dunamale (Aththanagalu Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:03:19 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:03:43 | Badalgama (Maha Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:00:35 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:01:42 | Manampitiya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-28 17:01:00 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:07:35 | Urawa (Nilwala Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:04:07 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-28 20:04:33 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:05:56 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.010 |  |
| 2026-12-28 20:01:15 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-28 20:04:44 | Hanwella (Kelani Ganga) | 0.90 | 🟢 Normal | -0.010 |  |
| 2026-12-28 20:01:16 | Rathnapura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.011 |  |
| 2026-12-28 20:05:43 | Thaldena (Mahaweli Ganga) | 0.89 | 🟢 Normal | -0.020 |  |
| 2026-12-28 20:03:06 | Magura (Kalu Ganga) | 2.28 | 🟢 Normal | -0.021 |  |
| 2026-12-28 20:06:15 | Baddegama (Gin Ganga) | 1.46 | 🟢 Normal | -0.029 |  |
| 2026-12-28 20:01:35 | Siyambalanduwa (Heda Oya) | 1.29 | 🟢 Normal | -0.030 |  |
| 2026-12-28 20:00:58 | Moragaswewa (Deduru Oya) | 0.76 | 🟢 Normal | -0.034 |  |
| 2026-12-28 20:05:19 | Putupaula (Kalu Ganga) | 1.03 | 🟢 Normal | -0.039 |  |
| 2026-12-28 20:03:27 | Ellagawa (Kalu Ganga) | 5.36 | 🟢 Normal | -0.049 |  |
| 2026-12-28 20:05:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.65 | 🟢 Normal | -0.088 |  |
| 2026-12-28 20:08:01 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.088 |  |
| 2026-12-28 20:03:18 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | -0.218 |  |

## River Water Level Charts by Station

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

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

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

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

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)