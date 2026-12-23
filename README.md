# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--23_10:24:57-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,270 measurements** from **39** stations.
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
| 2026-12-23 10:24:57 | Baddegama (Gin Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:20:40 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:10:39 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | -0.009 |  |
| 2026-12-23 10:09:24 | Badalgama (Maha Oya) | 2.39 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:08:07 | Kithulgala (Kelani Ganga) | 1.14 | 🟢 Normal | -0.073 |  |
| 2026-12-23 10:07:40 | Peradeniya (Mahaweli Ganga) | 2.03 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:07:36 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-23 10:07:30 | Panadugama (Nilwala Ganga) | 3.69 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-23 10:07:00 | Rathnapura (Kalu Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:06:23 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:06:20 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-23 10:06:00 | Magura (Kalu Ganga) | 1.35 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-23 10:05:51 | Glencourse (Kelani Ganga) | 9.26 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:04:52 | Putupaula (Kalu Ganga) | 0.29 | 🟢 Normal | -0.058 |  |
| 2026-12-23 10:04:43 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | -0.186 |  |
| 2026-12-23 10:04:27 | Giriulla (Maha Oya) | 1.22 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 10:04:15 | Thaldena (Mahaweli Ganga) | 0.68 | 🟢 Normal | -0.010 |  |
| 2026-12-23 10:04:08 | Moragaswewa (Deduru Oya) | 1.03 | 🟢 Normal | -0.029 |  |
| 2026-12-23 10:03:50 | Rathnapura (Kalu Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:03:45 | Ellagawa (Kalu Ganga) | 4.49 | 🟢 Normal | -0.010 |  |
| 2026-12-23 10:03:43 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:03:35 | Thalgahagoda (Nilwala Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:03:34 | Hanwella (Kelani Ganga) | 1.04 | 🟢 Normal | -0.030 |  |
| 2026-12-23 10:03:18 | Manampitiya (Mahaweli Ganga) | 1.57 | 🟢 Normal | -0.117 |  |
| 2026-12-23 10:03:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.23 | 🟢 Normal | -0.050 |  |
| 2026-12-23 10:03:03 | Thanthirimale (Malwathu Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:03:02 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:02:42 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-23 10:02:38 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:02:31 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:02:21 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-23 10:02:19 | Weraganthota (Mahaweli Ganga) | -1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-23 10:02:18 | Horowpothana (Yan Oya) | 2.29 | 🟢 Normal | -0.020 |  |
| 2026-12-23 10:02:15 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:02:07 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:01:51 | Padiyathalawa (Maduru Oya) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:01:50 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 10:01:42 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:01:32 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-23 10:00:59 | Dunamale (Aththanagalu Oya) | 1.35 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 10:06:00 | Magura (Kalu Ganga) | 1.35 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-23 10:07:30 | Panadugama (Nilwala Ganga) | 3.69 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-23 10:02:21 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-23 10:02:42 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-23 10:06:20 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-23 10:01:50 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 10:04:27 | Giriulla (Maha Oya) | 1.22 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 10:02:38 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:03:43 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:01:42 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:03:02 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:02:15 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:06:23 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:24:57 | Baddegama (Gin Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:01:51 | Padiyathalawa (Maduru Oya) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:05:51 | Glencourse (Kelani Ganga) | 9.26 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:02:31 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:00:59 | Dunamale (Aththanagalu Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:02:07 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:09:24 | Badalgama (Maha Oya) | 2.39 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:07:00 | Rathnapura (Kalu Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:03:03 | Thanthirimale (Malwathu Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:07:40 | Peradeniya (Mahaweli Ganga) | 2.03 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:20:40 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:03:35 | Thalgahagoda (Nilwala Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:10:39 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | -0.009 |  |
| 2026-12-23 10:02:19 | Weraganthota (Mahaweli Ganga) | -1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-23 10:03:45 | Ellagawa (Kalu Ganga) | 4.49 | 🟢 Normal | -0.010 |  |
| 2026-12-23 10:04:15 | Thaldena (Mahaweli Ganga) | 0.68 | 🟢 Normal | -0.010 |  |
| 2026-12-23 10:01:32 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-23 10:07:36 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-23 10:02:18 | Horowpothana (Yan Oya) | 2.29 | 🟢 Normal | -0.020 |  |
| 2026-12-23 10:04:08 | Moragaswewa (Deduru Oya) | 1.03 | 🟢 Normal | -0.029 |  |
| 2026-12-23 10:03:34 | Hanwella (Kelani Ganga) | 1.04 | 🟢 Normal | -0.030 |  |
| 2026-12-23 10:03:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.23 | 🟢 Normal | -0.050 |  |
| 2026-12-23 10:04:52 | Putupaula (Kalu Ganga) | 0.29 | 🟢 Normal | -0.058 |  |
| 2026-12-23 10:08:07 | Kithulgala (Kelani Ganga) | 1.14 | 🟢 Normal | -0.073 |  |
| 2026-12-23 10:03:18 | Manampitiya (Mahaweli Ganga) | 1.57 | 🟢 Normal | -0.117 |  |
| 2026-12-23 10:04:43 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | -0.186 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)