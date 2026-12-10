# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_09:08:49-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,574 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Horowpothana — Alert; 🟡 Moragaswewa — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 09:08:49 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:08:05 | Padiyathalawa (Maduru Oya) | 1.75 | 🟢 Normal | -0.045 |  |
| 2026-12-10 09:07:04 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | -0.039 |  |
| 2026-12-10 09:06:48 | Rathnapura (Kalu Ganga) | 1.93 | 🟢 Normal | -0.031 |  |
| 2026-12-10 09:06:14 | Badalgama (Maha Oya) | 3.99 | 🟢 Normal | -0.030 |  |
| 2026-12-10 09:06:06 | Glencourse (Kelani Ganga) | 10.44 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:05:36 | Holombuwa (Kelani Ganga) | 1.17 | 🟢 Normal | -0.032 |  |
| 2026-12-10 09:05:16 | Nakkala (Kumbukkan Oya) | 2.17 | 🟢 Normal | -0.038 |  |
| 2026-12-10 09:05:07 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:05:06 | Baddegama (Gin Ganga) | 1.33 | 🟢 Normal | -0.038 |  |
| 2026-12-10 09:04:57 | Pitabeddara (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:04:51 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.061 |  |
| 2026-12-10 09:04:46 | Katharagama (Menik Ganga) | 1.87 | 🟢 Normal | -0.010 |  |
| 2026-12-10 09:04:43 | Panadugama (Nilwala Ganga) | 4.04 | 🟢 Normal | -0.032 |  |
| 2026-12-10 09:04:28 | Putupaula (Kalu Ganga) | 0.74 | 🟢 Normal | -0.059 |  |
| 2026-12-10 09:04:27 | Magura (Kalu Ganga) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:04:17 | Weraganthota (Mahaweli Ganga) | 1.66 | 🟢 Normal | -0.152 |  |
| 2026-12-10 09:03:59 | Horowpothana (Yan Oya) | 6.85 | 🟡 Alert | -0.214 |  |
| 2026-12-10 09:03:36 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | -0.011 |  |
| 2026-12-10 09:03:35 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:03:19 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | -0.043 |  |
| 2026-12-10 09:03:15 | Peradeniya (Mahaweli Ganga) | 3.26 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-10 09:03:15 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:03:14 | Deraniyagala (Kelani Ganga) | 0.72 | 🟢 Normal | -0.064 |  |
| 2026-12-10 09:03:01 | Hanwella (Kelani Ganga) | 2.27 | 🟢 Normal | -0.040 |  |
| 2026-12-10 09:02:50 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.015 |  |
| 2026-12-10 09:02:44 | Giriulla (Maha Oya) | 2.98 | 🟢 Normal | -0.098 |  |
| 2026-12-10 09:02:30 | Moraketiya (Walawe Ganga) | 1.81 | 🟢 Normal | -0.010 |  |
| 2026-12-10 09:02:21 | Thaldena (Mahaweli Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:02:16 | Moragaswewa (Deduru Oya) | 5.60 | 🟡 Alert | -0.459 |  |
| 2026-12-10 09:01:58 | Thanamalwila (Kirindi Oya) | 1.47 | 🟢 Normal | -0.021 |  |
| 2026-12-10 09:01:37 | Nawalapitiya (Mahaweli Ganga) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:01:07 | Kuda Oya (Kirindi Oya) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:00:50 | Siyambalanduwa (Heda Oya) | 1.68 | 🟢 Normal | -0.033 |  |
| 2026-12-10 09:00:23 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:00:17 | Thanthirimale (Malwathu Oya) | 5.88 | 🟡 Alert | 0.071 | 🔺 Rising |
| 2026-12-10 08:26:42 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-10 09:00:17 | Thanthirimale (Malwathu Oya) | 5.88 | 🟡 Alert | 0.071 | 🔺 Rising |
| 2026-12-10 09:03:59 | Horowpothana (Yan Oya) | 6.85 | 🟡 Alert | -0.214 |  |
| 2026-12-10 09:02:16 | Moragaswewa (Deduru Oya) | 5.60 | 🟡 Alert | -0.459 |  |
| 2026-12-10 09:03:15 | Peradeniya (Mahaweli Ganga) | 3.26 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-10 09:03:35 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:01:37 | Nawalapitiya (Mahaweli Ganga) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:00:23 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:04:27 | Magura (Kalu Ganga) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:04:57 | Pitabeddara (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:05:07 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:06:06 | Glencourse (Kelani Ganga) | 10.44 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:02:21 | Thaldena (Mahaweli Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:08:49 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:01:07 | Kuda Oya (Kirindi Oya) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-10 09:04:46 | Katharagama (Menik Ganga) | 1.87 | 🟢 Normal | -0.010 |  |
| 2026-12-10 09:02:30 | Moraketiya (Walawe Ganga) | 1.81 | 🟢 Normal | -0.010 |  |
| 2026-12-10 09:03:36 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | -0.011 |  |
| 2026-12-10 09:02:50 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.015 |  |
| 2026-12-10 09:01:58 | Thanamalwila (Kirindi Oya) | 1.47 | 🟢 Normal | -0.021 |  |
| 2026-12-10 08:02:16 | Ellagawa (Kalu Ganga) | 5.79 | 🟢 Normal | -0.030 |  |
| 2026-12-10 09:06:14 | Badalgama (Maha Oya) | 3.99 | 🟢 Normal | -0.030 |  |
| 2026-12-10 09:06:48 | Rathnapura (Kalu Ganga) | 1.93 | 🟢 Normal | -0.031 |  |
| 2026-12-10 09:05:36 | Holombuwa (Kelani Ganga) | 1.17 | 🟢 Normal | -0.032 |  |
| 2026-12-10 09:04:43 | Panadugama (Nilwala Ganga) | 4.04 | 🟢 Normal | -0.032 |  |
| 2026-12-10 09:00:50 | Siyambalanduwa (Heda Oya) | 1.68 | 🟢 Normal | -0.033 |  |
| 2026-12-10 09:05:16 | Nakkala (Kumbukkan Oya) | 2.17 | 🟢 Normal | -0.038 |  |
| 2026-12-10 09:05:06 | Baddegama (Gin Ganga) | 1.33 | 🟢 Normal | -0.038 |  |
| 2026-12-10 09:07:04 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | -0.039 |  |
| 2026-12-10 09:03:01 | Hanwella (Kelani Ganga) | 2.27 | 🟢 Normal | -0.040 |  |
| 2026-12-10 09:03:19 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | -0.043 |  |
| 2026-12-10 09:08:05 | Padiyathalawa (Maduru Oya) | 1.75 | 🟢 Normal | -0.045 |  |
| 2026-12-10 09:04:28 | Putupaula (Kalu Ganga) | 0.74 | 🟢 Normal | -0.059 |  |
| 2026-12-10 09:04:51 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.061 |  |
| 2026-12-10 09:03:14 | Deraniyagala (Kelani Ganga) | 0.72 | 🟢 Normal | -0.064 |  |
| 2026-12-10 08:10:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.56 | 🟢 Normal | -0.085 |  |
| 2026-12-10 09:02:44 | Giriulla (Maha Oya) | 2.98 | 🟢 Normal | -0.098 |  |
| 2026-12-10 09:04:17 | Weraganthota (Mahaweli Ganga) | 1.66 | 🟢 Normal | -0.152 |  |
| 2026-12-10 08:14:00 | Galgamuwa (Mee Oya) | 2.96 | 🟢 Normal | -0.205 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)