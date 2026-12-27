# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_11:26:30-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,893 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 11:26:30 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:21:20 | Thalgahagoda (Nilwala Ganga) | 0.69 | 🟢 Normal | -0.020 |  |
| 2026-12-27 11:10:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.14 | 🟢 Normal | -0.091 |  |
| 2026-12-27 11:10:39 | Magura (Kalu Ganga) | 1.84 | 🟢 Normal | -0.030 |  |
| 2026-12-27 11:07:41 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:07:37 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | -0.018 |  |
| 2026-12-27 11:05:51 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:05:46 | Rathnapura (Kalu Ganga) | 1.63 | 🟢 Normal | -0.077 |  |
| 2026-12-27 11:05:30 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2026-12-27 11:05:16 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:04:56 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:04:51 | Galgamuwa (Mee Oya) | 0.24 | 🟢 Normal | -0.011 |  |
| 2026-12-27 11:04:36 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:03:43 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-27 11:03:40 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:03:40 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-12-27 11:03:40 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | -0.010 |  |
| 2026-12-27 11:03:23 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:03:08 | Katharagama (Menik Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:02:52 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:02:46 | Nakkala (Kumbukkan Oya) | 1.43 | 🟢 Normal | -0.010 |  |
| 2026-12-27 11:02:43 | Peradeniya (Mahaweli Ganga) | 1.99 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-27 11:02:21 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:02:17 | Thaldena (Mahaweli Ganga) | 0.87 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-27 11:02:12 | Weraganthota (Mahaweli Ganga) | -0.82 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-27 11:01:50 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-27 11:01:50 | Ellagawa (Kalu Ganga) | 5.08 | 🟢 Normal | -0.010 |  |
| 2026-12-27 11:01:49 | Dunamale (Aththanagalu Oya) | 1.36 | 🟢 Normal | -0.060 |  |
| 2026-12-27 11:01:43 | Manampitiya (Mahaweli Ganga) | 3.03 | 🟡 Alert | -0.020 |  |
| 2026-12-27 11:01:14 | Baddegama (Gin Ganga) | 1.67 | 🟢 Normal | -0.040 |  |
| 2026-12-27 11:01:03 | Thanthirimale (Malwathu Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:01:02 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.030 |  |
| 2026-12-27 11:00:53 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | -0.066 |  |
| 2026-12-27 11:00:19 | Siyambalanduwa (Heda Oya) | 1.36 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 11:01:43 | Manampitiya (Mahaweli Ganga) | 3.03 | 🟡 Alert | -0.020 |  |
| 2026-12-27 11:02:12 | Weraganthota (Mahaweli Ganga) | -0.82 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-27 11:02:43 | Peradeniya (Mahaweli Ganga) | 1.99 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-27 11:03:43 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-27 11:02:17 | Thaldena (Mahaweli Ganga) | 0.87 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-27 10:14:21 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.002 |  |
| 2026-12-27 11:04:36 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:26:30 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:02:21 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:03:23 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:02:52 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:04:56 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:00:19 | Siyambalanduwa (Heda Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:03:08 | Katharagama (Menik Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:07:41 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:05:51 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:01:03 | Thanthirimale (Malwathu Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:05:16 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:04:42 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:03:40 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 11:05:30 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2026-12-27 11:02:46 | Nakkala (Kumbukkan Oya) | 1.43 | 🟢 Normal | -0.010 |  |
| 2026-12-27 11:01:50 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-27 11:03:40 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-12-27 11:01:50 | Ellagawa (Kalu Ganga) | 5.08 | 🟢 Normal | -0.010 |  |
| 2026-12-27 11:03:40 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | -0.010 |  |
| 2026-12-27 11:04:51 | Galgamuwa (Mee Oya) | 0.24 | 🟢 Normal | -0.011 |  |
| 2026-12-27 10:01:39 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | -0.011 |  |
| 2026-12-27 11:07:37 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | -0.018 |  |
| 2026-12-27 11:21:20 | Thalgahagoda (Nilwala Ganga) | 0.69 | 🟢 Normal | -0.020 |  |
| 2026-12-27 10:34:12 | Panadugama (Nilwala Ganga) | 3.57 | 🟢 Normal | -0.030 |  |
| 2026-12-27 11:10:39 | Magura (Kalu Ganga) | 1.84 | 🟢 Normal | -0.030 |  |
| 2026-12-27 11:01:02 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.030 |  |
| 2026-12-27 11:01:14 | Baddegama (Gin Ganga) | 1.67 | 🟢 Normal | -0.040 |  |
| 2026-12-27 10:01:12 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.052 |  |
| 2026-12-27 11:01:49 | Dunamale (Aththanagalu Oya) | 1.36 | 🟢 Normal | -0.060 |  |
| 2026-12-27 11:00:53 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | -0.066 |  |
| 2026-12-27 11:05:46 | Rathnapura (Kalu Ganga) | 1.63 | 🟢 Normal | -0.077 |  |
| 2026-12-27 11:10:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.14 | 🟢 Normal | -0.091 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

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

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)