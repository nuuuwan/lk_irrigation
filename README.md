# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_05:41:58-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,001 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **12** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 05:41:58 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.22 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-14 05:36:54 | Deraniyagala (Kelani Ganga) | 0.72 | 🟢 Normal | -0.004 |  |
| 2026-12-14 05:19:10 | Magura (Kalu Ganga) | 2.59 | 🟢 Normal | -0.451 |  |
| 2026-12-14 05:15:38 | Rathnapura (Kalu Ganga) | 2.16 | 🟢 Normal | -0.128 |  |
| 2026-12-14 05:11:42 | Ellagawa (Kalu Ganga) | 5.66 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-14 05:09:34 | Badalgama (Maha Oya) | 3.15 | 🟢 Normal | 0.000 |  |
| 2026-12-14 05:08:53 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | -0.160 |  |
| 2026-12-14 05:07:07 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-14 05:06:37 | Thawalama (Gin Ganga) | 1.75 | 🟢 Normal | -0.029 |  |
| 2026-12-14 05:06:07 | Moraketiya (Walawe Ganga) | 1.07 | 🟢 Normal | -0.009 |  |
| 2026-12-14 05:05:55 | Katharagama (Menik Ganga) | 0.05 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-14 05:04:36 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 05:02:29 | Manampitiya (Mahaweli Ganga) | 3.35 | 🟡 Alert | -0.025 |  |
| 2026-12-14 04:00:49 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.576 | 🔺 Rising |
| 2026-12-14 05:41:58 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.22 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-14 05:02:51 | Giriulla (Maha Oya) | 2.21 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-14 04:36:46 | Putupaula (Kalu Ganga) | 0.73 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-13 18:04:09 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-13 18:04:03 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-14 04:05:23 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-14 04:00:48 | Thalgahagoda (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-14 05:02:18 | Hanwella (Kelani Ganga) | 2.38 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 05:05:55 | Katharagama (Menik Ganga) | 0.05 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-14 05:07:07 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-14 04:02:23 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 05:02:06 | Padiyathalawa (Maduru Oya) | 1.56 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 05:11:42 | Ellagawa (Kalu Ganga) | 5.66 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-14 04:29:31 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-14 05:01:44 | Moragaswewa (Deduru Oya) | 4.12 | 🟢 Normal | 0.000 |  |
| 2026-12-14 05:04:36 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-14 05:01:16 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-14 04:09:26 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-14 04:41:08 | Dunamale (Aththanagalu Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-14 05:09:34 | Badalgama (Maha Oya) | 3.15 | 🟢 Normal | 0.000 |  |
| 2026-12-14 05:36:54 | Deraniyagala (Kelani Ganga) | 0.72 | 🟢 Normal | -0.004 |  |
| 2026-12-14 04:41:09 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | -0.007 |  |
| 2026-12-14 05:06:07 | Moraketiya (Walawe Ganga) | 1.07 | 🟢 Normal | -0.009 |  |
| 2026-12-14 05:00:58 | Nakkala (Kumbukkan Oya) | 1.57 | 🟢 Normal | -0.010 |  |
| 2026-12-14 05:00:11 | Wellawaya (Kirindi Oya) | 0.94 | 🟢 Normal | -0.011 |  |
| 2026-12-14 05:03:22 | Panadugama (Nilwala Ganga) | 3.23 | 🟢 Normal | -0.014 |  |
| 2026-12-14 05:02:56 | Siyambalanduwa (Heda Oya) | 1.27 | 🟢 Normal | -0.020 |  |
| 2026-12-14 05:00:34 | Thaldena (Mahaweli Ganga) | 1.03 | 🟢 Normal | -0.025 |  |
| 2026-12-14 05:06:37 | Thawalama (Gin Ganga) | 1.75 | 🟢 Normal | -0.029 |  |
| 2026-12-14 05:02:38 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | -0.030 |  |
| 2026-12-13 18:02:28 | Thanthirimale (Malwathu Oya) | 2.60 | 🟢 Normal | -0.040 |  |
| 2026-12-14 05:00:20 | Glencourse (Kelani Ganga) | 10.50 | 🟢 Normal | -0.051 |  |
| 2026-12-14 04:03:52 | Peradeniya (Mahaweli Ganga) | 3.62 | 🟢 Normal | -0.081 |  |
| 2026-12-14 04:12:43 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.118 |  |
| 2026-12-14 05:15:38 | Rathnapura (Kalu Ganga) | 2.16 | 🟢 Normal | -0.128 |  |
| 2026-12-14 05:08:53 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | -0.160 |  |
| 2026-12-14 05:19:10 | Magura (Kalu Ganga) | 2.59 | 🟢 Normal | -0.451 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)