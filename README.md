# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_06:16:38-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,045 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **43** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 06:16:38 | Moraketiya (Walawe Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-14 06:11:02 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | -0.052 |  |
| 2026-12-14 06:10:28 | Baddegama (Gin Ganga) | 1.36 | 🟢 Normal | 36.000 | 🔺 Rising |
| 2026-12-14 06:10:26 | Baddegama (Gin Ganga) | 1.34 | 🟢 Normal | 36.000 | 🔺 Rising |
| 2026-12-14 06:10:08 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | 0.000 |  |
| 2026-12-14 06:09:54 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-14 06:09:11 | Ellagawa (Kalu Ganga) | 5.67 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 06:08:27 | Peradeniya (Mahaweli Ganga) | 3.56 | 🟢 Normal | -0.029 |  |
| 2026-12-14 06:08:16 | Manampitiya (Mahaweli Ganga) | 3.40 | 🟡 Alert | 0.154 | 🔺 Rising |
| 2026-12-14 06:07:15 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-14 06:05:39 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | -0.030 |  |
| 2026-12-14 06:05:21 | Deraniyagala (Kelani Ganga) | 0.70 | 🟢 Normal | -0.042 |  |
| 2026-12-14 06:05:13 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-14 06:05:05 | Thaldena (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.019 |  |
| 2026-12-14 06:04:57 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-14 06:04:57 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | -0.036 |  |
| 2026-12-14 06:04:37 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.497 |  |
| 2026-12-14 06:04:08 | Thalgahagoda (Nilwala Ganga) | 0.65 | 🟢 Normal | 0.340 | 🔺 Rising |
| 2026-12-14 06:04:08 | Katharagama (Menik Ganga) | 0.03 | 🟢 Normal | -0.021 |  |
| 2026-12-14 06:04:04 | Thanamalwila (Kirindi Oya) | 1.16 | 🟢 Normal | -0.076 |  |
| 2026-12-14 06:03:48 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-14 06:03:14 | Putupaula (Kalu Ganga) | 0.83 | 🟢 Normal | 0.600 | 🔺 Rising |
| 2026-12-14 06:03:12 | Giriulla (Maha Oya) | 2.26 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-14 06:02:33 | Weraganthota (Mahaweli Ganga) | -0.23 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-14 06:02:29 | Badalgama (Maha Oya) | 3.17 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-14 06:02:26 | Moraketiya (Walawe Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-14 06:02:24 | Hanwella (Kelani Ganga) | 2.35 | 🟢 Normal | -0.030 |  |
| 2026-12-14 06:02:19 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | 0.317 | 🔺 Rising |
| 2026-12-14 06:02:16 | Moragaswewa (Deduru Oya) | 4.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 06:02:11 | Panadugama (Nilwala Ganga) | 3.26 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-14 06:01:58 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 06:01:58 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.37 | 🟢 Normal | 0.450 | 🔺 Rising |
| 2026-12-14 06:01:55 | Glencourse (Kelani Ganga) | 10.35 | 🟢 Normal | -0.146 |  |
| 2026-12-14 06:01:40 | Rathnapura (Kalu Ganga) | 2.09 | 🟢 Normal | -0.091 |  |
| 2026-12-14 06:01:08 | Magura (Kalu Ganga) | 2.48 | 🟢 Normal | -0.157 |  |
| 2026-12-14 06:00:29 | Wellawaya (Kirindi Oya) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-14 06:00:27 | Dunamale (Aththanagalu Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-14 06:00:26 | Siyambalanduwa (Heda Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-14 06:00:19 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-14 05:59:47 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | -0.497 |  |
| 2026-12-14 05:57:05 | Thalgahagoda (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.340 | 🔺 Rising |
| 2026-12-14 05:56:14 | Putupaula (Kalu Ganga) | 0.76 | 🟢 Normal | 0.600 | 🔺 Rising |
| 2026-12-14 05:48:50 | Manampitiya (Mahaweli Ganga) | 3.35 | 🟡 Alert | 0.154 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 06:08:16 | Manampitiya (Mahaweli Ganga) | 3.40 | 🟡 Alert | 0.154 | 🔺 Rising |
| 2026-12-14 06:10:28 | Baddegama (Gin Ganga) | 1.36 | 🟢 Normal | 36.000 | 🔺 Rising |
| 2026-12-14 06:03:14 | Putupaula (Kalu Ganga) | 0.83 | 🟢 Normal | 0.600 | 🔺 Rising |
| 2026-12-14 06:01:58 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.37 | 🟢 Normal | 0.450 | 🔺 Rising |
| 2026-12-14 06:04:08 | Thalgahagoda (Nilwala Ganga) | 0.65 | 🟢 Normal | 0.340 | 🔺 Rising |
| 2026-12-14 06:02:19 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | 0.317 | 🔺 Rising |
| 2026-12-14 06:03:12 | Giriulla (Maha Oya) | 2.26 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-13 18:04:09 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 06:02:11 | Panadugama (Nilwala Ganga) | 3.26 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-14 06:02:29 | Badalgama (Maha Oya) | 3.17 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-14 06:02:33 | Weraganthota (Mahaweli Ganga) | -0.23 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-14 06:09:11 | Ellagawa (Kalu Ganga) | 5.67 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 06:01:58 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 06:02:16 | Moragaswewa (Deduru Oya) | 4.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 06:04:57 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-14 06:03:48 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-14 06:10:08 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | 0.000 |  |
| 2026-12-14 06:00:19 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-14 06:09:54 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-14 06:16:38 | Moraketiya (Walawe Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-14 06:00:27 | Dunamale (Aththanagalu Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-14 06:05:13 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-14 06:00:29 | Wellawaya (Kirindi Oya) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-14 05:00:58 | Nakkala (Kumbukkan Oya) | 1.57 | 🟢 Normal | -0.010 |  |
| 2026-12-14 06:00:26 | Siyambalanduwa (Heda Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-14 06:05:05 | Thaldena (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.019 |  |
| 2026-12-14 06:04:08 | Katharagama (Menik Ganga) | 0.03 | 🟢 Normal | -0.021 |  |
| 2026-12-14 06:08:27 | Peradeniya (Mahaweli Ganga) | 3.56 | 🟢 Normal | -0.029 |  |
| 2026-12-14 06:02:24 | Hanwella (Kelani Ganga) | 2.35 | 🟢 Normal | -0.030 |  |
| 2026-12-14 06:05:39 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | -0.030 |  |
| 2026-12-14 06:04:57 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | -0.036 |  |
| 2026-12-13 18:02:28 | Thanthirimale (Malwathu Oya) | 2.60 | 🟢 Normal | -0.040 |  |
| 2026-12-14 06:05:21 | Deraniyagala (Kelani Ganga) | 0.70 | 🟢 Normal | -0.042 |  |
| 2026-12-14 06:11:02 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | -0.052 |  |
| 2026-12-14 06:04:04 | Thanamalwila (Kirindi Oya) | 1.16 | 🟢 Normal | -0.076 |  |
| 2026-12-14 06:01:40 | Rathnapura (Kalu Ganga) | 2.09 | 🟢 Normal | -0.091 |  |
| 2026-12-14 06:01:55 | Glencourse (Kelani Ganga) | 10.35 | 🟢 Normal | -0.146 |  |
| 2026-12-14 06:01:08 | Magura (Kalu Ganga) | 2.48 | 🟢 Normal | -0.157 |  |
| 2026-12-14 06:04:37 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.497 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)