# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_10:32:35-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,173 measurements** from **39** stations.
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
| 2026-12-24 10:32:35 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | -0.008 |  |
| 2026-12-24 10:29:02 | Thalgahagoda (Nilwala Ganga) | 0.86 | 🟢 Normal | -0.029 |  |
| 2026-12-24 10:11:18 | Glencourse (Kelani Ganga) | 9.14 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:11:08 | Thawalama (Gin Ganga) | 1.85 | 🟢 Normal | -0.035 |  |
| 2026-12-24 10:08:41 | Magura (Kalu Ganga) | 2.32 | 🟢 Normal | -0.084 |  |
| 2026-12-24 10:07:04 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:06:58 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | 0.245 | 🔺 Rising |
| 2026-12-24 10:06:44 | Glencourse (Kelani Ganga) | 9.14 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:06:26 | Moragaswewa (Deduru Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:05:20 | Kithulgala (Kelani Ganga) | 1.23 | 🟢 Normal | -0.313 |  |
| 2026-12-24 10:04:58 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:04:46 | Thaldena (Mahaweli Ganga) | 0.83 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-24 10:04:43 | Padiyathalawa (Maduru Oya) | 2.15 | 🟢 Normal | 0.331 | 🔺 Rising |
| 2026-12-24 10:04:23 | Panadugama (Nilwala Ganga) | 3.95 | 🟢 Normal | -0.059 |  |
| 2026-12-24 10:04:22 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 10:04:20 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:04:13 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.039 |  |
| 2026-12-24 10:04:10 | Baddegama (Gin Ganga) | 1.72 | 🟢 Normal | -0.019 |  |
| 2026-12-24 10:04:02 | Weraganthota (Mahaweli Ganga) | -1.28 | 🟢 Normal | 0.175 | 🔺 Rising |
| 2026-12-24 10:03:55 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | -0.020 |  |
| 2026-12-24 10:03:24 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:03:20 | Manampitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 10:03:17 | Hanwella (Kelani Ganga) | 0.88 | 🟢 Normal | -0.040 |  |
| 2026-12-24 10:03:14 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:03:08 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | -0.010 |  |
| 2026-12-24 10:03:05 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.020 |  |
| 2026-12-24 10:03:00 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-24 10:02:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.33 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-24 10:02:35 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:02:20 | Pitabeddara (Nilwala Ganga) | 1.51 | 🟢 Normal | -0.021 |  |
| 2026-12-24 10:02:14 | Rathnapura (Kalu Ganga) | 1.18 | 🟢 Normal | -0.011 |  |
| 2026-12-24 10:02:13 | Siyambalanduwa (Heda Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:02:10 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:01:58 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:01:52 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:01:46 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:01:40 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:01:38 | Ellagawa (Kalu Ganga) | 4.73 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-24 10:01:14 | Katharagama (Menik Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-24 10:01:10 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.030 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 10:04:43 | Padiyathalawa (Maduru Oya) | 2.15 | 🟢 Normal | 0.331 | 🔺 Rising |
| 2026-12-24 10:06:58 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | 0.245 | 🔺 Rising |
| 2026-12-24 10:04:02 | Weraganthota (Mahaweli Ganga) | -1.28 | 🟢 Normal | 0.175 | 🔺 Rising |
| 2026-12-24 10:04:46 | Thaldena (Mahaweli Ganga) | 0.83 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-24 10:01:10 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-24 10:03:00 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-24 10:02:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.33 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-24 10:04:22 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 10:01:38 | Ellagawa (Kalu Ganga) | 4.73 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-24 10:03:20 | Manampitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 10:01:40 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:06:26 | Moragaswewa (Deduru Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:01:58 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:01:46 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:02:35 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:02:10 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:01:52 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:11:18 | Glencourse (Kelani Ganga) | 9.14 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:03:24 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:02:13 | Siyambalanduwa (Heda Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:03:14 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:07:04 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:04:20 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:04:58 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:32:35 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | -0.008 |  |
| 2026-12-24 10:01:14 | Katharagama (Menik Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-24 10:03:08 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | -0.010 |  |
| 2026-12-24 10:02:14 | Rathnapura (Kalu Ganga) | 1.18 | 🟢 Normal | -0.011 |  |
| 2026-12-24 10:04:10 | Baddegama (Gin Ganga) | 1.72 | 🟢 Normal | -0.019 |  |
| 2026-12-24 10:03:05 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.020 |  |
| 2026-12-24 10:03:55 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | -0.020 |  |
| 2026-12-24 10:02:20 | Pitabeddara (Nilwala Ganga) | 1.51 | 🟢 Normal | -0.021 |  |
| 2026-12-24 10:29:02 | Thalgahagoda (Nilwala Ganga) | 0.86 | 🟢 Normal | -0.029 |  |
| 2026-12-24 10:11:08 | Thawalama (Gin Ganga) | 1.85 | 🟢 Normal | -0.035 |  |
| 2026-12-24 10:04:13 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.039 |  |
| 2026-12-24 10:03:17 | Hanwella (Kelani Ganga) | 0.88 | 🟢 Normal | -0.040 |  |
| 2026-12-24 10:04:23 | Panadugama (Nilwala Ganga) | 3.95 | 🟢 Normal | -0.059 |  |
| 2026-12-24 10:08:41 | Magura (Kalu Ganga) | 2.32 | 🟢 Normal | -0.084 |  |
| 2026-12-24 10:05:20 | Kithulgala (Kelani Ganga) | 1.23 | 🟢 Normal | -0.313 |  |

## River Water Level Charts by Station

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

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

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)