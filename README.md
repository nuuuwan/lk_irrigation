# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--22_10:17:15-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **349,370 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 10:17:15 | Dunamale (Aththanagalu Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:13:17 | Thawalama (Gin Ganga) | 1.43 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-22 10:12:00 | Baddegama (Gin Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:08:46 | Manampitiya (Mahaweli Ganga) | 2.13 | 🟢 Normal | -0.018 |  |
| 2026-12-22 10:08:46 | Holombuwa (Kelani Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:08:19 | Badalgama (Maha Oya) | 2.45 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:08:04 | Peradeniya (Mahaweli Ganga) | 2.03 | 🟢 Normal | -0.018 |  |
| 2026-12-22 10:07:51 | Padiyathalawa (Maduru Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:07:32 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-22 10:06:58 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-22 10:06:47 | Panadugama (Nilwala Ganga) | 3.06 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:06:45 | Panadugama (Nilwala Ganga) | 3.06 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:06:30 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:06:20 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:04:23 | Hanwella (Kelani Ganga) | 1.14 | 🟢 Normal | -0.020 |  |
| 2026-12-22 10:04:16 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 10:04:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.80 | 🟢 Normal | -0.061 |  |
| 2026-12-22 10:04:03 | Rathnapura (Kalu Ganga) | 1.06 | 🟢 Normal | -0.010 |  |
| 2026-12-22 10:03:58 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:03:35 | Siyambalanduwa (Heda Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:03:30 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-22 10:03:21 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:03:21 | Putupaula (Kalu Ganga) | 0.30 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-22 10:03:11 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | -0.021 |  |
| 2026-12-22 10:03:06 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.030 |  |
| 2026-12-22 10:03:00 | Magura (Kalu Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:34 | Glencourse (Kelani Ganga) | 9.38 | 🟢 Normal | -0.011 |  |
| 2026-12-22 10:02:29 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:29 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:26 | Ellagawa (Kalu Ganga) | 4.54 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:18 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | -0.010 |  |
| 2026-12-22 10:02:14 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:14 | Holombuwa (Kelani Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:12 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:08 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | -0.051 |  |
| 2026-12-22 10:01:38 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:01:36 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:01:17 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-22 10:01:16 | Thanamalwila (Kirindi Oya) | 1.19 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-22 10:00:43 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:00:11 | Nakkala (Kumbukkan Oya) | 1.13 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 10:03:30 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-22 10:01:16 | Thanamalwila (Kirindi Oya) | 1.19 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-22 10:07:32 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-22 10:03:21 | Putupaula (Kalu Ganga) | 0.30 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-22 10:04:16 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 10:13:17 | Thawalama (Gin Ganga) | 1.43 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-22 10:00:11 | Nakkala (Kumbukkan Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:03:58 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:12 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:01:36 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:06:20 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:29 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:03:00 | Magura (Kalu Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:01:38 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:29 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:26 | Ellagawa (Kalu Ganga) | 4.54 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:12:00 | Baddegama (Gin Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:06:47 | Panadugama (Nilwala Ganga) | 3.06 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:07:51 | Padiyathalawa (Maduru Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:14 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:03:35 | Siyambalanduwa (Heda Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:17:15 | Dunamale (Aththanagalu Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:06:30 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:08:19 | Badalgama (Maha Oya) | 2.45 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:08:46 | Holombuwa (Kelani Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:03:21 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:00:43 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:04:03 | Rathnapura (Kalu Ganga) | 1.06 | 🟢 Normal | -0.010 |  |
| 2026-12-22 10:01:17 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-22 10:02:18 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | -0.010 |  |
| 2026-12-22 10:06:58 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-22 10:02:34 | Glencourse (Kelani Ganga) | 9.38 | 🟢 Normal | -0.011 |  |
| 2026-12-22 10:08:46 | Manampitiya (Mahaweli Ganga) | 2.13 | 🟢 Normal | -0.018 |  |
| 2026-12-22 10:08:04 | Peradeniya (Mahaweli Ganga) | 2.03 | 🟢 Normal | -0.018 |  |
| 2026-12-22 10:04:23 | Hanwella (Kelani Ganga) | 1.14 | 🟢 Normal | -0.020 |  |
| 2026-12-22 10:03:11 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | -0.021 |  |
| 2026-12-22 10:03:06 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.030 |  |
| 2026-12-22 10:02:08 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | -0.051 |  |
| 2026-12-22 10:04:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.80 | 🟢 Normal | -0.061 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)