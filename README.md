# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_15:21:47-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,839 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 15:21:47 | Horowpothana (Yan Oya) | 2.34 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-29 15:11:01 | Magura (Kalu Ganga) | 1.82 | 🟢 Normal | -0.021 |  |
| 2026-12-29 15:09:43 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:08:49 | Urawa (Nilwala Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:07:55 | Thalgahagoda (Nilwala Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:07:36 | Padiyathalawa (Maduru Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:06:48 | Galgamuwa (Mee Oya) | 0.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 15:06:15 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:06:08 | Weraganthota (Mahaweli Ganga) | -1.21 | 🟢 Normal | -0.132 |  |
| 2026-12-29 15:05:29 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-29 15:05:07 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:05:05 | Nawalapitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:04:45 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-29 15:04:38 | Pitabeddara (Nilwala Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:04:20 | Panadugama (Nilwala Ganga) | 3.07 | 🟢 Normal | -0.020 |  |
| 2026-12-29 15:04:13 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:03:39 | Putupaula (Kalu Ganga) | 0.54 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-29 15:03:38 | Thaldena (Mahaweli Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:03:31 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:03:31 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:03:15 | Moragaswewa (Deduru Oya) | 0.49 | 🟢 Normal | -0.019 |  |
| 2026-12-29 15:02:51 | Ellagawa (Kalu Ganga) | 5.09 | 🟢 Normal | -0.031 |  |
| 2026-12-29 15:02:36 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-29 15:02:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.65 | 🟢 Normal | -0.091 |  |
| 2026-12-29 15:02:33 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | -0.030 |  |
| 2026-12-29 15:02:27 | Hanwella (Kelani Ganga) | 0.89 | 🟢 Normal | -0.030 |  |
| 2026-12-29 15:02:26 | Dunamale (Aththanagalu Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:02:17 | Peradeniya (Mahaweli Ganga) | 1.75 | 🟢 Normal | -0.033 |  |
| 2026-12-29 15:02:13 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:02:10 | Manampitiya (Mahaweli Ganga) | 2.20 | 🟢 Normal | -0.010 |  |
| 2026-12-29 15:02:09 | Kuda Oya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:02:02 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:01:41 | Thawalama (Gin Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-29 15:01:38 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | -0.010 |  |
| 2026-12-29 15:01:31 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:01:25 | Rathnapura (Kalu Ganga) | 1.40 | 🟢 Normal | -0.043 |  |
| 2026-12-29 15:01:15 | Baddegama (Gin Ganga) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-29 15:01:06 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:00:57 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:00:06 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 15:04:45 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-29 15:03:39 | Putupaula (Kalu Ganga) | 0.54 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-29 15:02:36 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-29 15:05:29 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-29 15:21:47 | Horowpothana (Yan Oya) | 2.34 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-29 15:06:48 | Galgamuwa (Mee Oya) | 0.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 15:02:13 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:05:05 | Nawalapitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:03:31 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:04:38 | Pitabeddara (Nilwala Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:04:13 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:07:36 | Padiyathalawa (Maduru Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:00:57 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:01:06 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:02:26 | Dunamale (Aththanagalu Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:03:38 | Thaldena (Mahaweli Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:06:15 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:03:31 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:09:43 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:02:02 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:08:49 | Urawa (Nilwala Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:07:55 | Thalgahagoda (Nilwala Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:02:09 | Kuda Oya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:01:31 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 15:01:15 | Baddegama (Gin Ganga) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-29 15:01:41 | Thawalama (Gin Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-29 15:00:06 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-29 15:02:10 | Manampitiya (Mahaweli Ganga) | 2.20 | 🟢 Normal | -0.010 |  |
| 2026-12-29 15:01:38 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | -0.010 |  |
| 2026-12-29 15:03:15 | Moragaswewa (Deduru Oya) | 0.49 | 🟢 Normal | -0.019 |  |
| 2026-12-29 15:04:20 | Panadugama (Nilwala Ganga) | 3.07 | 🟢 Normal | -0.020 |  |
| 2026-12-29 15:11:01 | Magura (Kalu Ganga) | 1.82 | 🟢 Normal | -0.021 |  |
| 2026-12-29 15:02:33 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | -0.030 |  |
| 2026-12-29 15:02:27 | Hanwella (Kelani Ganga) | 0.89 | 🟢 Normal | -0.030 |  |
| 2026-12-29 15:02:51 | Ellagawa (Kalu Ganga) | 5.09 | 🟢 Normal | -0.031 |  |
| 2026-12-29 15:02:17 | Peradeniya (Mahaweli Ganga) | 1.75 | 🟢 Normal | -0.033 |  |
| 2026-12-29 15:01:25 | Rathnapura (Kalu Ganga) | 1.40 | 🟢 Normal | -0.043 |  |
| 2026-12-29 15:02:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.65 | 🟢 Normal | -0.091 |  |
| 2026-12-29 15:06:08 | Weraganthota (Mahaweli Ganga) | -1.21 | 🟢 Normal | -0.132 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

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

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)