# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_14:19:13-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,798 measurements** from **39** stations.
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
| 2026-12-29 14:19:13 | Rathnapura (Kalu Ganga) | 1.43 | 🟢 Normal | -0.023 |  |
| 2026-12-29 14:13:19 | Thalgahagoda (Nilwala Ganga) | 0.40 | 🟢 Normal | -0.021 |  |
| 2026-12-29 14:13:00 | Urawa (Nilwala Ganga) | 0.63 | 🟢 Normal | -0.010 |  |
| 2026-12-29 14:12:54 | Magura (Kalu Ganga) | 1.84 | 🟢 Normal | -0.019 |  |
| 2026-12-29 14:12:26 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:11:02 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-29 14:07:29 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-29 14:06:56 | Peradeniya (Mahaweli Ganga) | 1.78 | 🟢 Normal | -0.086 |  |
| 2026-12-29 14:06:51 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:06:10 | Galgamuwa (Mee Oya) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:06:08 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.125 | 🔺 Rising |
| 2026-12-29 14:06:03 | Dunamale (Aththanagalu Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:04:24 | Glencourse (Kelani Ganga) | 9.14 | 🟢 Normal | -0.020 |  |
| 2026-12-29 14:04:22 | Ellagawa (Kalu Ganga) | 5.12 | 🟢 Normal | -0.030 |  |
| 2026-12-29 14:04:14 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:04:07 | Kuda Oya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:03:49 | Manampitiya (Mahaweli Ganga) | 2.21 | 🟢 Normal | -0.010 |  |
| 2026-12-29 14:03:46 | Yaka Wewa (Ma Oya) | 0.67 | 🟢 Normal | -0.010 |  |
| 2026-12-29 14:03:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.74 | 🟢 Normal | -0.080 |  |
| 2026-12-29 14:03:14 | Hanwella (Kelani Ganga) | 0.92 | 🟢 Normal | -0.020 |  |
| 2026-12-29 14:03:13 | Thaldena (Mahaweli Ganga) | 0.73 | 🟢 Normal | -0.010 |  |
| 2026-12-29 14:02:54 | Panadugama (Nilwala Ganga) | 3.09 | 🟢 Normal | -0.030 |  |
| 2026-12-29 14:02:39 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | -0.020 |  |
| 2026-12-29 14:02:32 | Padiyathalawa (Maduru Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-29 14:02:25 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | -0.010 |  |
| 2026-12-29 14:02:18 | Weraganthota (Mahaweli Ganga) | -1.07 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-29 14:02:12 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:01:55 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:01:52 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:01:51 | Thawalama (Gin Ganga) | 1.48 | 🟢 Normal | -0.043 |  |
| 2026-12-29 14:01:46 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:01:27 | Pitabeddara (Nilwala Ganga) | 0.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 14:01:26 | Nawalapitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:01:21 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | -0.152 |  |
| 2026-12-29 14:01:11 | Baddegama (Gin Ganga) | 1.26 | 🟢 Normal | -0.023 |  |
| 2026-12-29 14:00:43 | Putupaula (Kalu Ganga) | 0.46 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-29 14:00:40 | Moragaswewa (Deduru Oya) | 0.51 | 🟢 Normal | -0.022 |  |
| 2026-12-29 14:00:24 | Nakkala (Kumbukkan Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:59:57 | Nakkala (Kumbukkan Oya) | 1.29 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 14:06:08 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.125 | 🔺 Rising |
| 2026-12-29 14:02:18 | Weraganthota (Mahaweli Ganga) | -1.07 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-29 14:11:02 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-29 14:00:43 | Putupaula (Kalu Ganga) | 0.46 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-29 13:12:27 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-29 14:01:27 | Pitabeddara (Nilwala Ganga) | 0.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 14:07:29 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-29 14:00:24 | Nakkala (Kumbukkan Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:01:26 | Nawalapitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:01:55 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:06:10 | Galgamuwa (Mee Oya) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:06:51 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:02:12 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:04:14 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:06:03 | Dunamale (Aththanagalu Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:12:26 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:01:52 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:04:07 | Kuda Oya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:01:46 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 14:02:25 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | -0.010 |  |
| 2026-12-29 14:03:46 | Yaka Wewa (Ma Oya) | 0.67 | 🟢 Normal | -0.010 |  |
| 2026-12-29 14:03:13 | Thaldena (Mahaweli Ganga) | 0.73 | 🟢 Normal | -0.010 |  |
| 2026-12-29 14:03:49 | Manampitiya (Mahaweli Ganga) | 2.21 | 🟢 Normal | -0.010 |  |
| 2026-12-29 14:13:00 | Urawa (Nilwala Ganga) | 0.63 | 🟢 Normal | -0.010 |  |
| 2026-12-29 14:02:32 | Padiyathalawa (Maduru Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-29 14:12:54 | Magura (Kalu Ganga) | 1.84 | 🟢 Normal | -0.019 |  |
| 2026-12-29 14:02:39 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | -0.020 |  |
| 2026-12-29 14:03:14 | Hanwella (Kelani Ganga) | 0.92 | 🟢 Normal | -0.020 |  |
| 2026-12-29 14:04:24 | Glencourse (Kelani Ganga) | 9.14 | 🟢 Normal | -0.020 |  |
| 2026-12-29 14:13:19 | Thalgahagoda (Nilwala Ganga) | 0.40 | 🟢 Normal | -0.021 |  |
| 2026-12-29 14:00:40 | Moragaswewa (Deduru Oya) | 0.51 | 🟢 Normal | -0.022 |  |
| 2026-12-29 14:01:11 | Baddegama (Gin Ganga) | 1.26 | 🟢 Normal | -0.023 |  |
| 2026-12-29 14:19:13 | Rathnapura (Kalu Ganga) | 1.43 | 🟢 Normal | -0.023 |  |
| 2026-12-29 14:04:22 | Ellagawa (Kalu Ganga) | 5.12 | 🟢 Normal | -0.030 |  |
| 2026-12-29 14:02:54 | Panadugama (Nilwala Ganga) | 3.09 | 🟢 Normal | -0.030 |  |
| 2026-12-29 14:01:51 | Thawalama (Gin Ganga) | 1.48 | 🟢 Normal | -0.043 |  |
| 2026-12-29 14:03:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.74 | 🟢 Normal | -0.080 |  |
| 2026-12-29 14:06:56 | Peradeniya (Mahaweli Ganga) | 1.78 | 🟢 Normal | -0.086 |  |
| 2026-12-29 14:01:21 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | -0.152 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)