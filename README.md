# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_14:29:19-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,768 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 14:29:19 | Dunamale (Aththanagalu Oya) | 2.04 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:12:11 | Peradeniya (Mahaweli Ganga) | 3.23 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:09:33 | Thalgahagoda (Nilwala Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:09:13 | Thanamalwila (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:09:11 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-10 14:08:10 | Glencourse (Kelani Ganga) | 10.28 | 🟢 Normal | -0.040 |  |
| 2026-12-10 14:07:12 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:06:24 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-10 14:05:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.34 | 🟢 Normal | -0.038 |  |
| 2026-12-10 14:05:20 | Badalgama (Maha Oya) | 3.87 | 🟢 Normal | -0.033 |  |
| 2026-12-10 14:05:15 | Horowpothana (Yan Oya) | 5.05 | 🟢 Normal | -0.423 |  |
| 2026-12-10 14:05:11 | Thanthirimale (Malwathu Oya) | 6.45 | 🟡 Alert | 16.258 | 🔺 Rising |
| 2026-12-10 14:05:03 | Holombuwa (Kelani Ganga) | 1.04 | 🟢 Normal | -0.020 |  |
| 2026-12-10 14:05:02 | Padiyathalawa (Maduru Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:05:00 | Galgamuwa (Mee Oya) | 2.60 | 🟢 Normal | -0.030 |  |
| 2026-12-10 14:04:56 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | -0.049 |  |
| 2026-12-10 14:04:52 | Padiyathalawa (Maduru Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:04:51 | Giriulla (Maha Oya) | 2.83 | 🟢 Normal | -0.020 |  |
| 2026-12-10 14:04:40 | Thanthirimale (Malwathu Oya) | 6.31 | 🟡 Alert | 16.258 | 🔺 Rising |
| 2026-12-10 14:04:37 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | -0.040 |  |
| 2026-12-10 14:04:00 | Katharagama (Menik Ganga) | 1.86 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:03:58 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | -0.011 |  |
| 2026-12-10 14:03:54 | Putupaula (Kalu Ganga) | 0.73 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-10 14:03:42 | Panadugama (Nilwala Ganga) | 3.94 | 🟢 Normal | -0.021 |  |
| 2026-12-10 14:03:42 | Thaldena (Mahaweli Ganga) | 1.34 | 🟢 Normal | -0.021 |  |
| 2026-12-10 14:03:34 | Pitabeddara (Nilwala Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:03:23 | Ellagawa (Kalu Ganga) | 5.52 | 🟢 Normal | -0.041 |  |
| 2026-12-10 14:02:58 | Baddegama (Gin Ganga) | 1.27 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-10 14:02:47 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:02:41 | Hanwella (Kelani Ganga) | 2.16 | 🟢 Normal | -0.020 |  |
| 2026-12-10 14:02:35 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:02:29 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:02:19 | Kithulgala (Kelani Ganga) | 1.49 | 🟢 Normal | -0.229 |  |
| 2026-12-10 14:02:05 | Rathnapura (Kalu Ganga) | 1.77 | 🟢 Normal | -0.026 |  |
| 2026-12-10 14:02:01 | Moragaswewa (Deduru Oya) | 4.58 | 🟢 Normal | -0.159 |  |
| 2026-12-10 14:01:33 | Nawalapitiya (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-10 14:00:50 | Nakkala (Kumbukkan Oya) | 2.04 | 🟢 Normal | -0.020 |  |
| 2026-12-10 14:00:20 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:00:10 | Siyambalanduwa (Heda Oya) | 1.55 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-10 14:05:11 | Thanthirimale (Malwathu Oya) | 6.45 | 🟡 Alert | 16.258 | 🔺 Rising |
| 2026-12-10 14:06:24 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-10 14:09:11 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-10 14:03:54 | Putupaula (Kalu Ganga) | 0.73 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-10 14:02:58 | Baddegama (Gin Ganga) | 1.27 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-10 14:02:35 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:02:29 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:03:34 | Pitabeddara (Nilwala Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:02:47 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:05:02 | Padiyathalawa (Maduru Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:29:19 | Dunamale (Aththanagalu Oya) | 2.04 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:04:00 | Katharagama (Menik Ganga) | 1.86 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:12:11 | Peradeniya (Mahaweli Ganga) | 3.23 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:07:12 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:09:33 | Thalgahagoda (Nilwala Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:00:20 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:09:13 | Thanamalwila (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:00:10 | Siyambalanduwa (Heda Oya) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-10 14:01:33 | Nawalapitiya (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-10 14:03:58 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | -0.011 |  |
| 2026-12-10 14:04:51 | Giriulla (Maha Oya) | 2.83 | 🟢 Normal | -0.020 |  |
| 2026-12-10 14:05:03 | Holombuwa (Kelani Ganga) | 1.04 | 🟢 Normal | -0.020 |  |
| 2026-12-10 14:02:41 | Hanwella (Kelani Ganga) | 2.16 | 🟢 Normal | -0.020 |  |
| 2026-12-10 14:00:50 | Nakkala (Kumbukkan Oya) | 2.04 | 🟢 Normal | -0.020 |  |
| 2026-12-10 14:03:42 | Thaldena (Mahaweli Ganga) | 1.34 | 🟢 Normal | -0.021 |  |
| 2026-12-10 14:03:42 | Panadugama (Nilwala Ganga) | 3.94 | 🟢 Normal | -0.021 |  |
| 2026-12-10 14:02:05 | Rathnapura (Kalu Ganga) | 1.77 | 🟢 Normal | -0.026 |  |
| 2026-12-10 14:05:00 | Galgamuwa (Mee Oya) | 2.60 | 🟢 Normal | -0.030 |  |
| 2026-12-10 14:05:20 | Badalgama (Maha Oya) | 3.87 | 🟢 Normal | -0.033 |  |
| 2026-12-10 14:05:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.34 | 🟢 Normal | -0.038 |  |
| 2026-12-10 14:08:10 | Glencourse (Kelani Ganga) | 10.28 | 🟢 Normal | -0.040 |  |
| 2026-12-10 14:04:37 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | -0.040 |  |
| 2026-12-10 14:03:23 | Ellagawa (Kalu Ganga) | 5.52 | 🟢 Normal | -0.041 |  |
| 2026-12-10 14:04:56 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | -0.049 |  |
| 2026-12-10 14:02:01 | Moragaswewa (Deduru Oya) | 4.58 | 🟢 Normal | -0.159 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |
| 2026-12-10 14:02:19 | Kithulgala (Kelani Ganga) | 1.49 | 🟢 Normal | -0.229 |  |
| 2026-12-10 14:05:15 | Horowpothana (Yan Oya) | 5.05 | 🟢 Normal | -0.423 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)