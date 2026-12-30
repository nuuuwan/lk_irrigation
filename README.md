# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_11:21:56-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,576 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 11:21:56 | Horowpothana (Yan Oya) | 3.00 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-30 11:13:06 | Holombuwa (Kelani Ganga) | 0.63 | 🟢 Normal | -0.053 |  |
| 2026-12-30 11:12:09 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 11:08:51 | Thalgahagoda (Nilwala Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-30 11:08:47 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | -0.021 |  |
| 2026-12-30 11:07:38 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | 0.317 | 🔺 Rising |
| 2026-12-30 11:07:10 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 11:07:05 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | -0.040 |  |
| 2026-12-30 11:06:49 | Giriulla (Maha Oya) | 1.95 | 🟢 Normal | -0.172 |  |
| 2026-12-30 11:06:37 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.118 |  |
| 2026-12-30 11:06:31 | Badalgama (Maha Oya) | 2.48 | 🟢 Normal | 0.250 | 🔺 Rising |
| 2026-12-30 11:05:47 | Thanamalwila (Kirindi Oya) | 2.42 | 🟢 Normal | -0.121 |  |
| 2026-12-30 11:04:39 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | -0.097 |  |
| 2026-12-30 11:04:28 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | -0.152 |  |
| 2026-12-30 11:04:25 | Moraketiya (Walawe Ganga) | 3.38 | 🟡 Alert | 0.216 | 🔺 Rising |
| 2026-12-30 11:04:20 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-30 11:03:44 | Ellagawa (Kalu Ganga) | 5.09 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-30 11:03:41 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-30 11:03:22 | Weraganthota (Mahaweli Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-30 11:03:17 | Siyambalanduwa (Heda Oya) | 2.15 | 🟢 Normal | -0.109 |  |
| 2026-12-30 11:03:14 | Manampitiya (Mahaweli Ganga) | 3.52 | 🟡 Alert | 0.167 | 🔺 Rising |
| 2026-12-30 11:03:11 | Nagalagam Street (Kelani Ganga) | 0.18 | 🟢 Normal | -0.127 |  |
| 2026-12-30 11:03:10 | Hanwella (Kelani Ganga) | 2.04 | 🟢 Normal | -0.040 |  |
| 2026-12-30 11:02:56 | Galgamuwa (Mee Oya) | 0.69 | 🟢 Normal | -0.028 |  |
| 2026-12-30 11:02:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.55 | 🟢 Normal | -0.043 |  |
| 2026-12-30 11:02:41 | Baddegama (Gin Ganga) | 1.50 | 🟢 Normal | -0.010 |  |
| 2026-12-30 11:02:32 | Dunamale (Aththanagalu Oya) | 1.48 | 🟢 Normal | -0.059 |  |
| 2026-12-30 11:02:13 | Katharagama (Menik Ganga) | 0.50 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-30 11:02:13 | Wellawaya (Kirindi Oya) | 1.68 | 🟢 Normal | -0.030 |  |
| 2026-12-30 11:02:04 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.023 |  |
| 2026-12-30 11:01:44 | Kithulgala (Kelani Ganga) | 1.44 | 🟢 Normal | -0.221 |  |
| 2026-12-30 11:01:42 | Magura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.021 |  |
| 2026-12-30 11:01:40 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 11:01:23 | Rathnapura (Kalu Ganga) | 2.62 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-30 11:01:15 | Kuda Oya (Kirindi Oya) | 2.15 | 🟢 Normal | -0.130 |  |
| 2026-12-30 11:01:06 | Thaldena (Mahaweli Ganga) | 1.49 | 🟢 Normal | -0.051 |  |
| 2026-12-30 11:00:39 | Thanthirimale (Malwathu Oya) | 1.63 | 🟢 Normal | -0.025 |  |
| 2026-12-30 11:00:34 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 11:00:28 | Nakkala (Kumbukkan Oya) | 2.10 | 🟢 Normal | -0.080 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 11:04:25 | Moraketiya (Walawe Ganga) | 3.38 | 🟡 Alert | 0.216 | 🔺 Rising |
| 2026-12-30 11:03:14 | Manampitiya (Mahaweli Ganga) | 3.52 | 🟡 Alert | 0.167 | 🔺 Rising |
| 2026-12-30 11:07:38 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | 0.317 | 🔺 Rising |
| 2026-12-30 11:06:31 | Badalgama (Maha Oya) | 2.48 | 🟢 Normal | 0.250 | 🔺 Rising |
| 2026-12-30 11:02:13 | Katharagama (Menik Ganga) | 0.50 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-30 11:03:44 | Ellagawa (Kalu Ganga) | 5.09 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-30 11:21:56 | Horowpothana (Yan Oya) | 3.00 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-30 11:01:23 | Rathnapura (Kalu Ganga) | 2.62 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-30 11:03:22 | Weraganthota (Mahaweli Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-30 11:07:10 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 11:01:40 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:11:08 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-30 11:04:20 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-30 11:03:41 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-30 11:12:09 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 11:08:51 | Thalgahagoda (Nilwala Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-30 11:02:41 | Baddegama (Gin Ganga) | 1.50 | 🟢 Normal | -0.010 |  |
| 2026-12-30 11:08:47 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | -0.021 |  |
| 2026-12-30 11:01:42 | Magura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.021 |  |
| 2026-12-30 11:02:04 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.023 |  |
| 2026-12-30 11:00:39 | Thanthirimale (Malwathu Oya) | 1.63 | 🟢 Normal | -0.025 |  |
| 2026-12-30 11:02:56 | Galgamuwa (Mee Oya) | 0.69 | 🟢 Normal | -0.028 |  |
| 2026-12-30 11:02:13 | Wellawaya (Kirindi Oya) | 1.68 | 🟢 Normal | -0.030 |  |
| 2026-12-30 11:03:10 | Hanwella (Kelani Ganga) | 2.04 | 🟢 Normal | -0.040 |  |
| 2026-12-30 11:07:05 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | -0.040 |  |
| 2026-12-30 11:02:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.55 | 🟢 Normal | -0.043 |  |
| 2026-12-30 11:01:06 | Thaldena (Mahaweli Ganga) | 1.49 | 🟢 Normal | -0.051 |  |
| 2026-12-30 11:13:06 | Holombuwa (Kelani Ganga) | 0.63 | 🟢 Normal | -0.053 |  |
| 2026-12-30 11:02:32 | Dunamale (Aththanagalu Oya) | 1.48 | 🟢 Normal | -0.059 |  |
| 2026-12-30 11:00:28 | Nakkala (Kumbukkan Oya) | 2.10 | 🟢 Normal | -0.080 |  |
| 2026-12-30 11:04:39 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | -0.097 |  |
| 2026-12-30 11:03:17 | Siyambalanduwa (Heda Oya) | 2.15 | 🟢 Normal | -0.109 |  |
| 2026-12-30 11:06:37 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.118 |  |
| 2026-12-30 11:05:47 | Thanamalwila (Kirindi Oya) | 2.42 | 🟢 Normal | -0.121 |  |
| 2026-12-30 11:03:11 | Nagalagam Street (Kelani Ganga) | 0.18 | 🟢 Normal | -0.127 |  |
| 2026-12-30 11:01:15 | Kuda Oya (Kirindi Oya) | 2.15 | 🟢 Normal | -0.130 |  |
| 2026-12-30 11:04:28 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | -0.152 |  |
| 2026-12-30 11:06:49 | Giriulla (Maha Oya) | 1.95 | 🟢 Normal | -0.172 |  |
| 2026-12-30 11:01:44 | Kithulgala (Kelani Ganga) | 1.44 | 🟢 Normal | -0.221 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)