# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_18:06:02-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,050 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 18:06:02 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:05:59 | Peradeniya (Mahaweli Ganga) | 1.66 | 🟢 Normal | -0.011 |  |
| 2026-12-28 18:05:56 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.010 |  |
| 2026-12-28 18:05:53 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:05:01 | Glencourse (Kelani Ganga) | 9.16 | 🟢 Normal | -0.019 |  |
| 2026-12-28 18:04:53 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:04:38 | Rathnapura (Kalu Ganga) | 1.51 | 🟢 Normal | -0.059 |  |
| 2026-12-28 18:04:35 | Baddegama (Gin Ganga) | 1.52 | 🟢 Normal | -0.020 |  |
| 2026-12-28 18:04:28 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | -0.010 |  |
| 2026-12-28 18:04:19 | Siyambalanduwa (Heda Oya) | 1.20 | 🟢 Normal | -0.019 |  |
| 2026-12-28 18:04:05 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:04:05 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.040 |  |
| 2026-12-28 18:03:53 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:03:41 | Manampitiya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:03:11 | Ellagawa (Kalu Ganga) | 5.47 | 🟢 Normal | -0.060 |  |
| 2026-12-28 18:03:04 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-28 18:02:49 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:02:23 | Hanwella (Kelani Ganga) | 0.94 | 🟢 Normal | -0.010 |  |
| 2026-12-28 18:02:22 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-28 18:02:13 | Kuda Oya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:02:05 | Badalgama (Maha Oya) | 2.24 | 🟢 Normal | -0.011 |  |
| 2026-12-28 18:02:00 | Putupaula (Kalu Ganga) | 1.10 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-28 18:01:31 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-28 18:01:21 | Moragaswewa (Deduru Oya) | 0.81 | 🟢 Normal | -0.072 |  |
| 2026-12-28 18:01:15 | Giriulla (Maha Oya) | 1.13 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-28 18:01:14 | Nawalapitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:01:11 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:00:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.80 | 🟢 Normal | -0.135 |  |
| 2026-12-28 18:00:44 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:00:10 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.23 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-28 17:21:27 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-28 17:16:36 | Thalgahagoda (Nilwala Ganga) | 0.49 | 🟢 Normal | 0.079 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 17:09:27 | Thaldena (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.135 | 🔺 Rising |
| 2026-12-28 18:02:22 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-28 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.23 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-28 18:03:04 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-28 18:02:00 | Putupaula (Kalu Ganga) | 1.10 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-28 18:01:31 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-28 18:01:15 | Giriulla (Maha Oya) | 1.13 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-28 18:00:10 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:01:14 | Nawalapitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:02:49 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:00:44 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 15:03:33 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-28 17:02:42 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-28 17:13:00 | Panadugama (Nilwala Ganga) | 2.96 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:06:02 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:05:53 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:04:53 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:03:53 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 17:03:29 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:03:41 | Manampitiya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-28 17:01:00 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 17:13:20 | Urawa (Nilwala Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:02:13 | Kuda Oya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:01:11 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:04:28 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | -0.010 |  |
| 2026-12-28 18:05:56 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.010 |  |
| 2026-12-28 18:02:23 | Hanwella (Kelani Ganga) | 0.94 | 🟢 Normal | -0.010 |  |
| 2026-12-28 17:01:17 | Padiyathalawa (Maduru Oya) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-28 18:02:05 | Badalgama (Maha Oya) | 2.24 | 🟢 Normal | -0.011 |  |
| 2026-12-28 18:05:59 | Peradeniya (Mahaweli Ganga) | 1.66 | 🟢 Normal | -0.011 |  |
| 2026-12-28 18:05:01 | Glencourse (Kelani Ganga) | 9.16 | 🟢 Normal | -0.019 |  |
| 2026-12-28 18:04:19 | Siyambalanduwa (Heda Oya) | 1.20 | 🟢 Normal | -0.019 |  |
| 2026-12-28 18:04:35 | Baddegama (Gin Ganga) | 1.52 | 🟢 Normal | -0.020 |  |
| 2026-12-28 18:04:05 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.040 |  |
| 2026-12-28 18:04:38 | Rathnapura (Kalu Ganga) | 1.51 | 🟢 Normal | -0.059 |  |
| 2026-12-28 18:03:11 | Ellagawa (Kalu Ganga) | 5.47 | 🟢 Normal | -0.060 |  |
| 2026-12-28 18:01:21 | Moragaswewa (Deduru Oya) | 0.81 | 🟢 Normal | -0.072 |  |
| 2026-12-28 17:02:19 | Magura (Kalu Ganga) | 2.31 | 🟢 Normal | -0.089 |  |
| 2026-12-28 18:00:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.80 | 🟢 Normal | -0.135 |  |

## River Water Level Charts by Station

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)