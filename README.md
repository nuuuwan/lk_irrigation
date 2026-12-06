# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_16:30:50-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,275 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 16:30:50 | Horowpothana (Yan Oya) | 5.75 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-06 16:17:56 | Magura (Kalu Ganga) | 2.04 | 🟢 Normal | -0.009 |  |
| 2026-12-06 16:15:14 | Baddegama (Gin Ganga) | 2.11 | 🟢 Normal | -0.026 |  |
| 2026-12-06 16:14:49 | Rathnapura (Kalu Ganga) | 1.78 | 🟢 Normal | 0.218 | 🔺 Rising |
| 2026-12-06 16:11:21 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-06 16:11:19 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:10:20 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.42 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:09:32 | Norwood (Kelani Ganga) | 1.14 | 🟢 Normal | -0.041 |  |
| 2026-12-06 16:08:41 | Padiyathalawa (Maduru Oya) | 3.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:08:33 | Peradeniya (Mahaweli Ganga) | 4.54 | 🟢 Normal | 0.354 | 🔺 Rising |
| 2026-12-06 16:07:50 | Ellagawa (Kalu Ganga) | 5.11 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 16:07:37 | Panadugama (Nilwala Ganga) | 4.59 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-06 16:07:10 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-06 16:07:08 | Thalgahagoda (Nilwala Ganga) | 1.46 | 🟡 Alert | 0.000 |  |
| 2026-12-06 16:06:31 | Putupaula (Kalu Ganga) | 0.98 | 🟢 Normal | 1.227 | 🔺 Rising |
| 2026-12-06 16:06:26 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:06:06 | Pitabeddara (Nilwala Ganga) | 2.40 | 🟢 Normal | 1.011 | 🔺 Rising |
| 2026-12-06 16:05:32 | Glencourse (Kelani Ganga) | 9.84 | 🟢 Normal | -0.030 |  |
| 2026-12-06 16:05:11 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.031 |  |
| 2026-12-06 16:05:03 | Putupaula (Kalu Ganga) | 0.95 | 🟢 Normal | 1.227 | 🔺 Rising |
| 2026-12-06 16:04:56 | Deraniyagala (Kelani Ganga) | 0.93 | 🟢 Normal | 0.178 | 🔺 Rising |
| 2026-12-06 16:04:33 | Hanwella (Kelani Ganga) | 1.63 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 16:04:05 | Giriulla (Maha Oya) | 1.86 | 🟢 Normal | -0.020 |  |
| 2026-12-06 16:03:34 | Galgamuwa (Mee Oya) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:03:16 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:03:12 | Kithulgala (Kelani Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:03:11 | Urawa (Nilwala Ganga) | 2.20 | 🟢 Normal | 1.253 | 🔺 Rising |
| 2026-12-06 16:02:46 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:02:34 | Manampitiya (Mahaweli Ganga) | 4.11 | 🟡 Alert | -0.050 |  |
| 2026-12-06 16:02:24 | Nawalapitiya (Mahaweli Ganga) | 1.61 | 🟢 Normal | 0.216 | 🔺 Rising |
| 2026-12-06 16:02:15 | Badalgama (Maha Oya) | 3.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:02:08 | Weraganthota (Mahaweli Ganga) | 0.64 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-06 16:02:02 | Siyambalanduwa (Heda Oya) | 1.03 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 16:02:01 | Moragaswewa (Deduru Oya) | 4.38 | 🟢 Normal | -0.020 |  |
| 2026-12-06 16:01:55 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:01:49 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:01:37 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:01:14 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:01:01 | Thanthirimale (Malwathu Oya) | 2.07 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 16:07:08 | Thalgahagoda (Nilwala Ganga) | 1.46 | 🟡 Alert | 0.000 |  |
| 2026-12-06 16:02:34 | Manampitiya (Mahaweli Ganga) | 4.11 | 🟡 Alert | -0.050 |  |
| 2026-12-06 16:03:11 | Urawa (Nilwala Ganga) | 2.20 | 🟢 Normal | 1.253 | 🔺 Rising |
| 2026-12-06 16:06:31 | Putupaula (Kalu Ganga) | 0.98 | 🟢 Normal | 1.227 | 🔺 Rising |
| 2026-12-06 16:06:06 | Pitabeddara (Nilwala Ganga) | 2.40 | 🟢 Normal | 1.011 | 🔺 Rising |
| 2026-12-06 16:08:33 | Peradeniya (Mahaweli Ganga) | 4.54 | 🟢 Normal | 0.354 | 🔺 Rising |
| 2026-12-06 16:14:49 | Rathnapura (Kalu Ganga) | 1.78 | 🟢 Normal | 0.218 | 🔺 Rising |
| 2026-12-06 16:02:24 | Nawalapitiya (Mahaweli Ganga) | 1.61 | 🟢 Normal | 0.216 | 🔺 Rising |
| 2026-12-06 16:04:56 | Deraniyagala (Kelani Ganga) | 0.93 | 🟢 Normal | 0.178 | 🔺 Rising |
| 2026-12-06 16:02:08 | Weraganthota (Mahaweli Ganga) | 0.64 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-06 16:07:37 | Panadugama (Nilwala Ganga) | 4.59 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-06 15:03:46 | Thaldena (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-06 16:30:50 | Horowpothana (Yan Oya) | 5.75 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-06 16:07:10 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-06 16:02:02 | Siyambalanduwa (Heda Oya) | 1.03 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 16:11:21 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-06 16:04:33 | Hanwella (Kelani Ganga) | 1.63 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 16:07:50 | Ellagawa (Kalu Ganga) | 5.11 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 16:03:12 | Kithulgala (Kelani Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:01:37 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:02:46 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:01:14 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:03:34 | Galgamuwa (Mee Oya) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:08:41 | Padiyathalawa (Maduru Oya) | 3.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:01:49 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:11:19 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:06:26 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:02:15 | Badalgama (Maha Oya) | 3.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:01:01 | Thanthirimale (Malwathu Oya) | 2.07 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:01:55 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:03:16 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:10:20 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.42 | 🟢 Normal | 0.000 |  |
| 2026-12-06 16:17:56 | Magura (Kalu Ganga) | 2.04 | 🟢 Normal | -0.009 |  |
| 2026-12-06 16:02:01 | Moragaswewa (Deduru Oya) | 4.38 | 🟢 Normal | -0.020 |  |
| 2026-12-06 16:04:05 | Giriulla (Maha Oya) | 1.86 | 🟢 Normal | -0.020 |  |
| 2026-12-06 16:15:14 | Baddegama (Gin Ganga) | 2.11 | 🟢 Normal | -0.026 |  |
| 2026-12-06 16:05:32 | Glencourse (Kelani Ganga) | 9.84 | 🟢 Normal | -0.030 |  |
| 2026-12-06 16:05:11 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.031 |  |
| 2026-12-06 16:09:32 | Norwood (Kelani Ganga) | 1.14 | 🟢 Normal | -0.041 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)