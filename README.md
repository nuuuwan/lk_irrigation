# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_23:03:01-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,513 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Panadugama — Minor Flood; 🟡 Thalgahagoda — Alert; 🟡 Urawa — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **20** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 23:03:01 | Pitabeddara (Nilwala Ganga) | 3.75 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-06 23:03:00 | Thaldena (Mahaweli Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-06 23:02:58 | Moraketiya (Walawe Ganga) | 2.40 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-06 23:02:38 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 23:02:36 | Moragaswewa (Deduru Oya) | 4.23 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 23:02:30 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-06 23:02:28 | Thawalama (Gin Ganga) | 2.94 | 🟢 Normal | 0.167 | 🔺 Rising |
| 2026-12-06 23:02:26 | Deraniyagala (Kelani Ganga) | 1.06 | 🟢 Normal | -0.081 |  |
| 2026-12-06 23:02:21 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-06 23:02:07 | Siyambalanduwa (Heda Oya) | 2.92 | 🟢 Normal | 0.151 | 🔺 Rising |
| 2026-12-06 23:02:03 | Manampitiya (Mahaweli Ganga) | 4.35 | 🟠 Minor Flood | 0.066 | 🔺 Rising |
| 2026-12-06 23:01:34 | Giriulla (Maha Oya) | 3.28 | 🟢 Normal | 0.736 | 🔺 Rising |
| 2026-12-06 23:01:31 | Panadugama (Nilwala Ganga) | 6.01 | 🟠 Minor Flood | 0.063 | 🔺 Rising |
| 2026-12-06 23:01:28 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 23:00:30 | Nawalapitiya (Mahaweli Ganga) | 1.53 | 🟢 Normal | -0.050 |  |
| 2026-12-06 22:27:34 | Ellagawa (Kalu Ganga) | 5.70 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-06 22:21:10 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.004 |  |
| 2026-12-06 22:19:15 | Peradeniya (Mahaweli Ganga) | 3.90 | 🟢 Normal | -0.064 |  |
| 2026-12-06 22:19:06 | Horowpothana (Yan Oya) | 5.98 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-06 22:17:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.28 | 🟢 Normal | -0.024 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 23:02:03 | Manampitiya (Mahaweli Ganga) | 4.35 | 🟠 Minor Flood | 0.066 | 🔺 Rising |
| 2026-12-06 23:01:31 | Panadugama (Nilwala Ganga) | 6.01 | 🟠 Minor Flood | 0.063 | 🔺 Rising |
| 2026-12-06 22:04:55 | Thalgahagoda (Nilwala Ganga) | 1.52 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-06 22:05:08 | Urawa (Nilwala Ganga) | 2.52 | 🟡 Alert | -0.231 |  |
| 2026-12-06 18:02:00 | Weraganthota (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.921 | 🔺 Rising |
| 2026-12-06 23:01:34 | Giriulla (Maha Oya) | 3.28 | 🟢 Normal | 0.736 | 🔺 Rising |
| 2026-12-06 22:02:03 | Glencourse (Kelani Ganga) | 10.78 | 🟢 Normal | 0.312 | 🔺 Rising |
| 2026-12-06 23:02:28 | Thawalama (Gin Ganga) | 2.94 | 🟢 Normal | 0.167 | 🔺 Rising |
| 2026-12-06 23:02:07 | Siyambalanduwa (Heda Oya) | 2.92 | 🟢 Normal | 0.151 | 🔺 Rising |
| 2026-12-06 22:03:52 | Nakkala (Kumbukkan Oya) | 1.81 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-06 22:27:34 | Ellagawa (Kalu Ganga) | 5.70 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-06 22:05:40 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-06 22:06:58 | Baddegama (Gin Ganga) | 2.45 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-06 22:09:32 | Hanwella (Kelani Ganga) | 1.68 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-06 22:01:16 | Magura (Kalu Ganga) | 2.17 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-06 23:02:58 | Moraketiya (Walawe Ganga) | 2.40 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-06 23:03:01 | Pitabeddara (Nilwala Ganga) | 3.75 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-06 22:19:06 | Horowpothana (Yan Oya) | 5.98 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-06 23:02:30 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-06 23:02:21 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-06 23:02:36 | Moragaswewa (Deduru Oya) | 4.23 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 22:04:59 | Katharagama (Menik Ganga) | 0.03 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-06 23:02:38 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 22:21:10 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.004 |  |
| 2026-12-06 23:01:28 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 22:04:14 | Rathnapura (Kalu Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:14:00 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-06 22:06:30 | Badalgama (Maha Oya) | 3.03 | 🟢 Normal | -0.010 |  |
| 2026-12-06 23:03:00 | Thaldena (Mahaweli Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-06 17:08:27 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | -0.018 |  |
| 2026-12-06 22:08:24 | Putupaula (Kalu Ganga) | 0.74 | 🟢 Normal | -0.019 |  |
| 2026-12-06 22:11:56 | Norwood (Kelani Ganga) | 0.97 | 🟢 Normal | -0.020 |  |
| 2026-12-06 22:17:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.28 | 🟢 Normal | -0.024 |  |
| 2026-12-06 23:00:30 | Nawalapitiya (Mahaweli Ganga) | 1.53 | 🟢 Normal | -0.050 |  |
| 2026-12-06 22:07:48 | Padiyathalawa (Maduru Oya) | 2.80 | 🟢 Normal | -0.051 |  |
| 2026-12-06 22:19:15 | Peradeniya (Mahaweli Ganga) | 3.90 | 🟢 Normal | -0.064 |  |
| 2026-12-06 23:02:26 | Deraniyagala (Kelani Ganga) | 1.06 | 🟢 Normal | -0.081 |  |
| 2026-12-06 22:05:30 | Holombuwa (Kelani Ganga) | 1.28 | 🟢 Normal | -0.172 |  |
| 2026-12-06 22:08:51 | Kuda Oya (Kirindi Oya) | 1.28 | 🟢 Normal | -2.384 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)