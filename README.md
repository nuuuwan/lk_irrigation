# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_16:27:54-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,294 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **17** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 16:27:54 | Moragaswewa (Deduru Oya) | 1.25 | 🟢 Normal | 0.004 |  |
| 2026-12-25 16:21:01 | Thawalama (Gin Ganga) | 1.69 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-25 16:16:49 | Thalgahagoda (Nilwala Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:10:03 | Peradeniya (Mahaweli Ganga) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:09:52 | Baddegama (Gin Ganga) | 1.90 | 🟢 Normal | -0.049 |  |
| 2026-12-25 16:08:18 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:07:39 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:06:51 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:06:40 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:06:14 | Panadugama (Nilwala Ganga) | 3.72 | 🟢 Normal | -0.060 |  |
| 2026-12-25 16:06:10 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:05:59 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:04:52 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:04:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.68 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-25 16:04:40 | Ellagawa (Kalu Ganga) | 4.65 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 16:04:22 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:04:16 | Glencourse (Kelani Ganga) | 9.12 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 16:03:36 | Manampitiya (Mahaweli Ganga) | 3.71 | 🟡 Alert | -0.020 |  |
| 2026-12-25 16:03:13 | Kithulgala (Kelani Ganga) | 1.73 | 🟢 Normal | 0.254 | 🔺 Rising |
| 2026-12-25 16:21:01 | Thawalama (Gin Ganga) | 1.69 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-25 16:01:52 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-25 16:04:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.68 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-25 16:01:17 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-25 16:00:51 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-25 16:03:44 | Rathnapura (Kalu Ganga) | 1.12 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-25 16:00:18 | Nakkala (Kumbukkan Oya) | 1.74 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-25 16:04:40 | Ellagawa (Kalu Ganga) | 4.65 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 15:12:05 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 16:27:54 | Moragaswewa (Deduru Oya) | 1.25 | 🟢 Normal | 0.004 |  |
| 2026-12-25 16:00:08 | Weraganthota (Mahaweli Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:02:24 | Wellawaya (Kirindi Oya) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:03:06 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-25 14:04:05 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:06:40 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:01:43 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:07:39 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:04:16 | Glencourse (Kelani Ganga) | 9.12 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:02:13 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:06:51 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:04:52 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:05:59 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:06:10 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:10:03 | Peradeniya (Mahaweli Ganga) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:08:18 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:16:49 | Thalgahagoda (Nilwala Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:04:22 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-25 16:03:33 | Hanwella (Kelani Ganga) | 0.85 | 🟢 Normal | -0.010 |  |
| 2026-12-25 16:02:57 | Badalgama (Maha Oya) | 2.41 | 🟢 Normal | -0.010 |  |
| 2026-12-25 16:02:08 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | -0.010 |  |
| 2026-12-25 16:02:53 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.011 |  |
| 2026-12-25 16:01:27 | Magura (Kalu Ganga) | 1.73 | 🟢 Normal | -0.020 |  |
| 2026-12-25 16:00:18 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.020 |  |
| 2026-12-25 16:09:52 | Baddegama (Gin Ganga) | 1.90 | 🟢 Normal | -0.049 |  |
| 2026-12-25 16:06:14 | Panadugama (Nilwala Ganga) | 3.72 | 🟢 Normal | -0.060 |  |
| 2026-12-25 16:03:26 | Siyambalanduwa (Heda Oya) | 2.65 | 🟢 Normal | -0.096 |  |
| 2026-12-25 16:03:03 | Padiyathalawa (Maduru Oya) | 3.50 | 🟢 Normal | -0.229 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)