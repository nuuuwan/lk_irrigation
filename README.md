# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_13:11:52-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,064 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 13:11:52 | Katharagama (Menik Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-07 13:11:15 | Horowpothana (Yan Oya) | 6.12 | 🟡 Alert | 0.018 | 🔺 Rising |
| 2026-12-07 13:09:34 | Dunamale (Aththanagalu Oya) | 1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-07 13:09:29 | Urawa (Nilwala Ganga) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-07 13:08:14 | Holombuwa (Kelani Ganga) | 2.30 | 🟢 Normal | 0.317 | 🔺 Rising |
| 2026-12-07 13:07:43 | Badalgama (Maha Oya) | 3.43 | 🟢 Normal | -0.038 |  |
| 2026-12-07 13:07:23 | Rathnapura (Kalu Ganga) | 1.91 | 🟢 Normal | -0.010 |  |
| 2026-12-07 13:06:24 | Galgamuwa (Mee Oya) | 1.39 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-07 13:06:01 | Glencourse (Kelani Ganga) | 10.50 | 🟢 Normal | 0.161 | 🔺 Rising |
| 2026-12-07 13:05:52 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-07 13:05:34 | Manampitiya (Mahaweli Ganga) | 4.76 | 🟠 Minor Flood | 0.128 | 🔺 Rising |
| 2026-12-07 13:05:14 | Hanwella (Kelani Ganga) | 2.20 | 🟢 Normal | -0.040 |  |
| 2026-12-07 13:05:00 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | 0.164 | 🔺 Rising |
| 2026-12-07 13:04:59 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-07 13:04:16 | Moragaswewa (Deduru Oya) | 3.62 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-07 13:04:04 | Peradeniya (Mahaweli Ganga) | 4.60 | 🟢 Normal | -0.019 |  |
| 2026-12-07 13:04:04 | Wellawaya (Kirindi Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-07 13:03:45 | Ellagawa (Kalu Ganga) | 5.86 | 🟢 Normal | -0.040 |  |
| 2026-12-07 13:03:42 | Kithulgala (Kelani Ganga) | 1.89 | 🟢 Normal | 0.191 | 🔺 Rising |
| 2026-12-07 13:03:30 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-07 13:03:11 | Thaldena (Mahaweli Ganga) | 1.32 | 🟢 Normal | -0.030 |  |
| 2026-12-07 13:03:11 | Siyambalanduwa (Heda Oya) | 2.78 | 🟢 Normal | -0.308 |  |
| 2026-12-07 13:03:05 | Putupaula (Kalu Ganga) | 0.95 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-07 13:02:53 | Giriulla (Maha Oya) | 2.44 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-07 13:02:52 | Nawalapitiya (Mahaweli Ganga) | 1.69 | 🟢 Normal | -0.049 |  |
| 2026-12-07 13:02:42 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.33 | 🟢 Normal | -0.031 |  |
| 2026-12-07 13:02:39 | Magura (Kalu Ganga) | 2.04 | 🟢 Normal | -0.021 |  |
| 2026-12-07 13:02:22 | Deraniyagala (Kelani Ganga) | 1.06 | 🟢 Normal | -0.033 |  |
| 2026-12-07 13:02:18 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 13:02:12 | Weraganthota (Mahaweli Ganga) | 2.61 | 🟢 Normal | 0.251 | 🔺 Rising |
| 2026-12-07 13:02:08 | Nakkala (Kumbukkan Oya) | 2.08 | 🟢 Normal | -0.039 |  |
| 2026-12-07 13:02:06 | Yaka Wewa (Ma Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-07 13:02:05 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | -0.260 |  |
| 2026-12-07 13:01:56 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-07 13:01:47 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-07 13:01:46 | Baddegama (Gin Ganga) | 2.67 | 🟢 Normal | 0.000 |  |
| 2026-12-07 13:00:54 | Thanthirimale (Malwathu Oya) | 1.95 | 🟢 Normal | -0.020 |  |
| 2026-12-07 13:00:22 | Pitabeddara (Nilwala Ganga) | 1.70 | 🟢 Normal | -0.076 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 13:05:34 | Manampitiya (Mahaweli Ganga) | 4.76 | 🟠 Minor Flood | 0.128 | 🔺 Rising |
| 2026-12-07 13:02:18 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 13:11:15 | Horowpothana (Yan Oya) | 6.12 | 🟡 Alert | 0.018 | 🔺 Rising |
| 2026-12-07 12:11:02 | Panadugama (Nilwala Ganga) | 5.92 | 🟡 Alert | -0.028 |  |
| 2026-12-07 13:08:14 | Holombuwa (Kelani Ganga) | 2.30 | 🟢 Normal | 0.317 | 🔺 Rising |
| 2026-12-07 13:02:12 | Weraganthota (Mahaweli Ganga) | 2.61 | 🟢 Normal | 0.251 | 🔺 Rising |
| 2026-12-07 13:03:42 | Kithulgala (Kelani Ganga) | 1.89 | 🟢 Normal | 0.191 | 🔺 Rising |
| 2026-12-07 13:05:00 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | 0.164 | 🔺 Rising |
| 2026-12-07 13:06:01 | Glencourse (Kelani Ganga) | 10.50 | 🟢 Normal | 0.161 | 🔺 Rising |
| 2026-12-07 13:02:53 | Giriulla (Maha Oya) | 2.44 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-07 13:01:56 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-07 13:06:24 | Galgamuwa (Mee Oya) | 1.39 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-07 13:04:16 | Moragaswewa (Deduru Oya) | 3.62 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-07 13:03:05 | Putupaula (Kalu Ganga) | 0.95 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-07 13:02:06 | Yaka Wewa (Ma Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-07 13:03:30 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-07 13:01:46 | Baddegama (Gin Ganga) | 2.67 | 🟢 Normal | 0.000 |  |
| 2026-12-07 13:04:59 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-07 13:05:52 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-07 13:09:34 | Dunamale (Aththanagalu Oya) | 1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-07 13:11:52 | Katharagama (Menik Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-07 13:09:29 | Urawa (Nilwala Ganga) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-07 13:07:23 | Rathnapura (Kalu Ganga) | 1.91 | 🟢 Normal | -0.010 |  |
| 2026-12-07 13:04:04 | Wellawaya (Kirindi Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-07 13:01:47 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-07 13:04:04 | Peradeniya (Mahaweli Ganga) | 4.60 | 🟢 Normal | -0.019 |  |
| 2026-12-07 13:00:54 | Thanthirimale (Malwathu Oya) | 1.95 | 🟢 Normal | -0.020 |  |
| 2026-12-07 13:02:39 | Magura (Kalu Ganga) | 2.04 | 🟢 Normal | -0.021 |  |
| 2026-12-07 13:03:11 | Thaldena (Mahaweli Ganga) | 1.32 | 🟢 Normal | -0.030 |  |
| 2026-12-07 13:02:42 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.33 | 🟢 Normal | -0.031 |  |
| 2026-12-07 13:02:22 | Deraniyagala (Kelani Ganga) | 1.06 | 🟢 Normal | -0.033 |  |
| 2026-12-07 13:07:43 | Badalgama (Maha Oya) | 3.43 | 🟢 Normal | -0.038 |  |
| 2026-12-07 13:02:08 | Nakkala (Kumbukkan Oya) | 2.08 | 🟢 Normal | -0.039 |  |
| 2026-12-07 13:03:45 | Ellagawa (Kalu Ganga) | 5.86 | 🟢 Normal | -0.040 |  |
| 2026-12-07 13:05:14 | Hanwella (Kelani Ganga) | 2.20 | 🟢 Normal | -0.040 |  |
| 2026-12-07 13:02:52 | Nawalapitiya (Mahaweli Ganga) | 1.69 | 🟢 Normal | -0.049 |  |
| 2026-12-07 13:00:22 | Pitabeddara (Nilwala Ganga) | 1.70 | 🟢 Normal | -0.076 |  |
| 2026-12-07 13:02:05 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | -0.260 |  |
| 2026-12-07 13:03:11 | Siyambalanduwa (Heda Oya) | 2.78 | 🟢 Normal | -0.308 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)