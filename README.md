# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_02:31:35-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,905 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 02:31:35 | Hanwella (Kelani Ganga) | 2.31 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-14 02:21:49 | Magura (Kalu Ganga) | 3.06 | 🟢 Normal | -0.047 |  |
| 2026-12-14 02:14:04 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-14 02:11:53 | Manampitiya (Mahaweli Ganga) | 3.58 | 🟡 Alert | -0.043 |  |
| 2026-12-14 02:11:09 | Panadugama (Nilwala Ganga) | 3.26 | 🟢 Normal | -0.009 |  |
| 2026-12-14 02:10:37 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:09:59 | Nawalapitiya (Mahaweli Ganga) | 1.37 | 🟢 Normal | -0.037 |  |
| 2026-12-14 02:09:28 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.89 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-14 02:09:24 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.489 | 🔺 Rising |
| 2026-12-14 02:07:11 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:06:44 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:06:17 | Dunamale (Aththanagalu Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:06:10 | Badalgama (Maha Oya) | 3.09 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-14 02:06:04 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:05:46 | Siyambalanduwa (Heda Oya) | 1.40 | 🟢 Normal | -0.011 |  |
| 2026-12-14 02:05:19 | Rathnapura (Kalu Ganga) | 2.43 | 🟢 Normal | -0.073 |  |
| 2026-12-14 02:04:29 | Peradeniya (Mahaweli Ganga) | 3.74 | 🟢 Normal | -0.067 |  |
| 2026-12-14 02:04:16 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:04:12 | Thawalama (Gin Ganga) | 1.81 | 🟢 Normal | -0.010 |  |
| 2026-12-14 02:04:00 | Giriulla (Maha Oya) | 1.96 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 02:03:48 | Holombuwa (Kelani Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-14 02:03:34 | Moraketiya (Walawe Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:03:09 | Kithulgala (Kelani Ganga) | 1.25 | 🟢 Normal | -0.061 |  |
| 2026-12-14 02:02:15 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:02:00 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:01:55 | Glencourse (Kelani Ganga) | 10.68 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:01:48 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:01:37 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-14 02:01:24 | Nakkala (Kumbukkan Oya) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:01:22 | Padiyathalawa (Maduru Oya) | 1.52 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-14 02:01:21 | Moragaswewa (Deduru Oya) | 4.11 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 02:00:39 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | -0.020 |  |
| 2026-12-14 02:00:09 | Thaldena (Mahaweli Ganga) | 1.08 | 🟢 Normal | -0.041 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 02:11:53 | Manampitiya (Mahaweli Ganga) | 3.58 | 🟡 Alert | -0.043 |  |
| 2026-12-14 02:09:24 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.489 | 🔺 Rising |
| 2026-12-14 01:03:44 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | 0.288 | 🔺 Rising |
| 2026-12-14 02:31:35 | Hanwella (Kelani Ganga) | 2.31 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-14 01:12:52 | Putupaula (Kalu Ganga) | 0.59 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-14 02:01:37 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-14 02:14:04 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-13 18:04:09 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 02:04:00 | Giriulla (Maha Oya) | 1.96 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 02:06:10 | Badalgama (Maha Oya) | 3.09 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-14 02:01:22 | Padiyathalawa (Maduru Oya) | 1.52 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-13 18:04:03 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-14 02:09:28 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.89 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-14 02:01:21 | Moragaswewa (Deduru Oya) | 4.11 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 02:01:24 | Nakkala (Kumbukkan Oya) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:02:00 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-14 01:01:49 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:01:48 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:06:04 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:04:16 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:01:55 | Glencourse (Kelani Ganga) | 10.68 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:03:34 | Moraketiya (Walawe Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:06:17 | Dunamale (Aththanagalu Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:10:37 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:07:11 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:02:15 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-14 02:11:09 | Panadugama (Nilwala Ganga) | 3.26 | 🟢 Normal | -0.009 |  |
| 2026-12-14 02:04:12 | Thawalama (Gin Ganga) | 1.81 | 🟢 Normal | -0.010 |  |
| 2026-12-14 02:03:48 | Holombuwa (Kelani Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-14 02:05:46 | Siyambalanduwa (Heda Oya) | 1.40 | 🟢 Normal | -0.011 |  |
| 2026-12-14 02:00:39 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | -0.020 |  |
| 2026-12-14 02:09:59 | Nawalapitiya (Mahaweli Ganga) | 1.37 | 🟢 Normal | -0.037 |  |
| 2026-12-13 18:02:28 | Thanthirimale (Malwathu Oya) | 2.60 | 🟢 Normal | -0.040 |  |
| 2026-12-14 02:00:09 | Thaldena (Mahaweli Ganga) | 1.08 | 🟢 Normal | -0.041 |  |
| 2026-12-14 02:21:49 | Magura (Kalu Ganga) | 3.06 | 🟢 Normal | -0.047 |  |
| 2026-12-14 01:00:13 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | -0.054 |  |
| 2026-12-14 02:03:09 | Kithulgala (Kelani Ganga) | 1.25 | 🟢 Normal | -0.061 |  |
| 2026-12-14 02:04:29 | Peradeniya (Mahaweli Ganga) | 3.74 | 🟢 Normal | -0.067 |  |
| 2026-12-14 02:05:19 | Rathnapura (Kalu Ganga) | 2.43 | 🟢 Normal | -0.073 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)