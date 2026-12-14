# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_10:24:17-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,205 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 10:24:17 | Panadugama (Nilwala Ganga) | 3.36 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 10:21:40 | Thalgahagoda (Nilwala Ganga) | 0.62 | 🟢 Normal | -0.028 |  |
| 2026-12-14 10:12:59 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | -0.022 |  |
| 2026-12-14 10:10:05 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | -0.011 |  |
| 2026-12-14 10:10:01 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | -0.019 |  |
| 2026-12-14 10:08:54 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-14 10:07:36 | Magura (Kalu Ganga) | 2.04 | 🟢 Normal | -0.135 |  |
| 2026-12-14 10:06:29 | Thanthirimale (Malwathu Oya) | 2.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:06:05 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | -0.046 |  |
| 2026-12-14 10:05:43 | Ellagawa (Kalu Ganga) | 5.56 | 🟢 Normal | -0.029 |  |
| 2026-12-14 10:05:34 | Galgamuwa (Mee Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:05:22 | Horowpothana (Yan Oya) | 2.35 | 🟢 Normal | -0.009 |  |
| 2026-12-14 10:04:57 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | -0.028 |  |
| 2026-12-14 10:04:21 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | -0.041 |  |
| 2026-12-14 10:04:18 | Badalgama (Maha Oya) | 3.34 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-14 10:04:10 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | -0.022 |  |
| 2026-12-14 10:04:09 | Moragaswewa (Deduru Oya) | 4.16 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-14 10:03:36 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:03:30 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:03:19 | Hanwella (Kelani Ganga) | 2.14 | 🟢 Normal | -0.070 |  |
| 2026-12-14 10:03:16 | Giriulla (Maha Oya) | 2.26 | 🟢 Normal | -0.050 |  |
| 2026-12-14 10:03:14 | Wellawaya (Kirindi Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:03:11 | Putupaula (Kalu Ganga) | 0.84 | 🟢 Normal | -0.058 |  |
| 2026-12-14 10:03:08 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:03:02 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.011 |  |
| 2026-12-14 10:02:49 | Nakkala (Kumbukkan Oya) | 1.49 | 🟢 Normal | -0.020 |  |
| 2026-12-14 10:02:36 | Weraganthota (Mahaweli Ganga) | 0.31 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-14 10:02:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.42 | 🟢 Normal | -0.050 |  |
| 2026-12-14 10:02:17 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:02:13 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 10:02:10 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | -0.019 |  |
| 2026-12-14 10:02:07 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:01:26 | Rathnapura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.042 |  |
| 2026-12-14 10:01:18 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:01:17 | Thaldena (Mahaweli Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-14 10:01:17 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-14 10:00:48 | Manampitiya (Mahaweli Ganga) | 3.73 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-14 10:00:34 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.030 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 10:00:48 | Manampitiya (Mahaweli Ganga) | 3.73 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-14 10:02:36 | Weraganthota (Mahaweli Ganga) | 0.31 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-14 10:08:54 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-14 10:02:13 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 10:04:18 | Badalgama (Maha Oya) | 3.34 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-14 10:04:09 | Moragaswewa (Deduru Oya) | 4.16 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-14 10:24:17 | Panadugama (Nilwala Ganga) | 3.36 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 10:03:14 | Wellawaya (Kirindi Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:01:18 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:02:31 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:05:34 | Galgamuwa (Mee Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:02:07 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:02:17 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:03:36 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:03:08 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:03:30 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:06:29 | Thanthirimale (Malwathu Oya) | 2.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 10:05:22 | Horowpothana (Yan Oya) | 2.35 | 🟢 Normal | -0.009 |  |
| 2026-12-14 10:01:17 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-14 10:01:17 | Thaldena (Mahaweli Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-14 10:03:02 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.011 |  |
| 2026-12-14 10:10:05 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | -0.011 |  |
| 2026-12-14 10:10:01 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | -0.019 |  |
| 2026-12-14 10:02:10 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | -0.019 |  |
| 2026-12-14 10:02:49 | Nakkala (Kumbukkan Oya) | 1.49 | 🟢 Normal | -0.020 |  |
| 2026-12-14 10:04:10 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | -0.022 |  |
| 2026-12-14 10:12:59 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | -0.022 |  |
| 2026-12-14 10:21:40 | Thalgahagoda (Nilwala Ganga) | 0.62 | 🟢 Normal | -0.028 |  |
| 2026-12-14 10:04:57 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | -0.028 |  |
| 2026-12-14 10:05:43 | Ellagawa (Kalu Ganga) | 5.56 | 🟢 Normal | -0.029 |  |
| 2026-12-14 10:00:34 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.030 |  |
| 2026-12-14 10:04:21 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | -0.041 |  |
| 2026-12-14 10:01:26 | Rathnapura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.042 |  |
| 2026-12-14 10:06:05 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | -0.046 |  |
| 2026-12-14 10:03:16 | Giriulla (Maha Oya) | 2.26 | 🟢 Normal | -0.050 |  |
| 2026-12-14 10:02:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.42 | 🟢 Normal | -0.050 |  |
| 2026-12-14 10:03:11 | Putupaula (Kalu Ganga) | 0.84 | 🟢 Normal | -0.058 |  |
| 2026-12-14 10:03:19 | Hanwella (Kelani Ganga) | 2.14 | 🟢 Normal | -0.070 |  |
| 2026-12-14 10:07:36 | Magura (Kalu Ganga) | 2.04 | 🟢 Normal | -0.135 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)