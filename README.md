# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_17:31:08-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,880 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 17:31:08 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:18:49 | Dunamale (Aththanagalu Oya) | 1.84 | 🟢 Normal | -0.065 |  |
| 2026-12-10 17:17:30 | Panadugama (Nilwala Ganga) | 3.88 | 🟢 Normal | -0.016 |  |
| 2026-12-10 17:14:53 | Thalgahagoda (Nilwala Ganga) | 1.25 | 🟢 Normal | -0.031 |  |
| 2026-12-10 17:12:03 | Pitabeddara (Nilwala Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:12:02 | Rathnapura (Kalu Ganga) | 1.72 | 🟢 Normal | -0.020 |  |
| 2026-12-10 17:10:23 | Manampitiya (Mahaweli Ganga) | 5.11 | 🟠 Minor Flood | -0.026 |  |
| 2026-12-10 17:10:15 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:09:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.28 | 🟢 Normal | -0.019 |  |
| 2026-12-10 17:08:20 | Peradeniya (Mahaweli Ganga) | 3.10 | 🟢 Normal | -0.097 |  |
| 2026-12-10 17:07:58 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:07:35 | Badalgama (Maha Oya) | 3.77 | 🟢 Normal | -0.033 |  |
| 2026-12-10 17:06:50 | Urawa (Nilwala Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:05:41 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | -0.009 |  |
| 2026-12-10 17:05:38 | Moragaswewa (Deduru Oya) | 4.44 | 🟢 Normal | -0.019 |  |
| 2026-12-10 17:05:27 | Katharagama (Menik Ganga) | 1.54 | 🟢 Normal | -0.047 |  |
| 2026-12-10 17:05:21 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:05:18 | Magura (Kalu Ganga) | 1.53 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-10 17:05:02 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:04:59 | Horowpothana (Yan Oya) | 4.26 | 🟢 Normal | -0.225 |  |
| 2026-12-10 17:04:37 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-10 17:04:01 | Wellawaya (Kirindi Oya) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-10 17:03:30 | Galgamuwa (Mee Oya) | 2.46 | 🟢 Normal | -0.036 |  |
| 2026-12-10 17:03:01 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:02:59 | Thanthirimale (Malwathu Oya) | 6.66 | 🟡 Alert | 0.072 | 🔺 Rising |
| 2026-12-10 17:02:50 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.076 |  |
| 2026-12-10 17:02:40 | Thaldena (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-10 17:02:35 | Putupaula (Kalu Ganga) | 0.79 | 🟢 Normal | -0.052 |  |
| 2026-12-10 17:02:34 | Hanwella (Kelani Ganga) | 2.07 | 🟢 Normal | -0.030 |  |
| 2026-12-10 17:02:14 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:02:02 | Glencourse (Kelani Ganga) | 10.24 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 17:01:50 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:01:43 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-10 17:01:40 | Nakkala (Kumbukkan Oya) | 1.96 | 🟢 Normal | -0.020 |  |
| 2026-12-10 17:01:30 | Ellagawa (Kalu Ganga) | 5.42 | 🟢 Normal | -0.021 |  |
| 2026-12-10 17:01:22 | Giriulla (Maha Oya) | 2.65 | 🟢 Normal | -0.050 |  |
| 2026-12-10 17:01:12 | Nawalapitiya (Mahaweli Ganga) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-10 17:00:49 | Siyambalanduwa (Heda Oya) | 1.47 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 17:10:23 | Manampitiya (Mahaweli Ganga) | 5.11 | 🟠 Minor Flood | -0.026 |  |
| 2026-12-10 17:02:59 | Thanthirimale (Malwathu Oya) | 6.66 | 🟡 Alert | 0.072 | 🔺 Rising |
| 2026-12-10 17:05:18 | Magura (Kalu Ganga) | 1.53 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-10 17:01:43 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-10 17:04:37 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-10 17:02:02 | Glencourse (Kelani Ganga) | 10.24 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 17:07:58 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:12:03 | Pitabeddara (Nilwala Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:02:14 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:03:01 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:10:15 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:05:21 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:05:02 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:06:50 | Urawa (Nilwala Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:31:08 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:01:50 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-10 17:05:41 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | -0.009 |  |
| 2026-12-10 17:04:01 | Wellawaya (Kirindi Oya) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-10 17:02:40 | Thaldena (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-10 17:01:12 | Nawalapitiya (Mahaweli Ganga) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-10 17:17:30 | Panadugama (Nilwala Ganga) | 3.88 | 🟢 Normal | -0.016 |  |
| 2026-12-10 17:05:38 | Moragaswewa (Deduru Oya) | 4.44 | 🟢 Normal | -0.019 |  |
| 2026-12-10 17:09:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.28 | 🟢 Normal | -0.019 |  |
| 2026-12-10 17:12:02 | Rathnapura (Kalu Ganga) | 1.72 | 🟢 Normal | -0.020 |  |
| 2026-12-10 17:01:40 | Nakkala (Kumbukkan Oya) | 1.96 | 🟢 Normal | -0.020 |  |
| 2026-12-10 17:00:49 | Siyambalanduwa (Heda Oya) | 1.47 | 🟢 Normal | -0.020 |  |
| 2026-12-10 17:01:30 | Ellagawa (Kalu Ganga) | 5.42 | 🟢 Normal | -0.021 |  |
| 2026-12-10 17:02:34 | Hanwella (Kelani Ganga) | 2.07 | 🟢 Normal | -0.030 |  |
| 2026-12-10 17:14:53 | Thalgahagoda (Nilwala Ganga) | 1.25 | 🟢 Normal | -0.031 |  |
| 2026-12-10 17:07:35 | Badalgama (Maha Oya) | 3.77 | 🟢 Normal | -0.033 |  |
| 2026-12-10 17:03:30 | Galgamuwa (Mee Oya) | 2.46 | 🟢 Normal | -0.036 |  |
| 2026-12-10 17:05:27 | Katharagama (Menik Ganga) | 1.54 | 🟢 Normal | -0.047 |  |
| 2026-12-10 17:01:22 | Giriulla (Maha Oya) | 2.65 | 🟢 Normal | -0.050 |  |
| 2026-12-10 17:02:35 | Putupaula (Kalu Ganga) | 0.79 | 🟢 Normal | -0.052 |  |
| 2026-12-10 17:18:49 | Dunamale (Aththanagalu Oya) | 1.84 | 🟢 Normal | -0.065 |  |
| 2026-12-10 17:02:50 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.076 |  |
| 2026-12-10 17:08:20 | Peradeniya (Mahaweli Ganga) | 3.10 | 🟢 Normal | -0.097 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |
| 2026-12-10 17:04:59 | Horowpothana (Yan Oya) | 4.26 | 🟢 Normal | -0.225 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)