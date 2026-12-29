# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_04:13:12-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,300 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **28** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 04:13:12 | Holombuwa (Kelani Ganga) | 1.03 | 🟢 Normal | -0.295 |  |
| 2026-12-30 04:11:31 | Panadugama (Nilwala Ganga) | 3.41 | 🟢 Normal | -0.036 |  |
| 2026-12-30 04:09:33 | Baddegama (Gin Ganga) | 1.56 | 🟢 Normal | -0.019 |  |
| 2026-12-30 04:08:16 | Thaldena (Mahaweli Ganga) | 2.26 | 🟢 Normal | -0.207 |  |
| 2026-12-30 04:07:22 | Moraketiya (Walawe Ganga) | 3.03 | 🟡 Alert | 1.834 | 🔺 Rising |
| 2026-12-30 04:06:49 | Thalgahagoda (Nilwala Ganga) | 0.57 | 🟢 Normal | -108.000 |  |
| 2026-12-30 04:06:49 | Putupaula (Kalu Ganga) | 0.61 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-30 04:06:48 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | -108.000 |  |
| 2026-12-30 04:06:03 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-30 04:06:02 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | -0.020 |  |
| 2026-12-30 04:05:49 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | -0.352 |  |
| 2026-12-30 04:05:28 | Siyambalanduwa (Heda Oya) | 3.61 | 🟢 Normal | -0.411 |  |
| 2026-12-30 04:04:55 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-30 04:04:31 | Moragaswewa (Deduru Oya) | 0.84 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-30 04:04:24 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-30 04:04:20 | Wellawaya (Kirindi Oya) | 2.87 | 🟢 Normal | 0.777 | 🔺 Rising |
| 2026-12-30 04:04:20 | Magura (Kalu Ganga) | 2.00 | 🟢 Normal | -0.029 |  |
| 2026-12-30 04:03:26 | Rathnapura (Kalu Ganga) | 1.46 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-30 04:03:22 | Glencourse (Kelani Ganga) | 10.77 | 🟢 Normal | -0.130 |  |
| 2026-12-30 04:02:27 | Dunamale (Aththanagalu Oya) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-30 04:02:09 | Hanwella (Kelani Ganga) | 1.78 | 🟢 Normal | 0.637 | 🔺 Rising |
| 2026-12-30 04:01:51 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-30 04:01:35 | Peradeniya (Mahaweli Ganga) | 2.09 | 🟢 Normal | -0.042 |  |
| 2026-12-30 04:01:22 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | -0.010 |  |
| 2026-12-30 04:01:17 | Manampitiya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-30 04:01:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.44 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-30 03:59:57 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:55:35 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | -0.352 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 04:07:22 | Moraketiya (Walawe Ganga) | 3.03 | 🟡 Alert | 1.834 | 🔺 Rising |
| 2026-12-30 04:04:20 | Wellawaya (Kirindi Oya) | 2.87 | 🟢 Normal | 0.777 | 🔺 Rising |
| 2026-12-30 04:02:09 | Hanwella (Kelani Ganga) | 1.78 | 🟢 Normal | 0.637 | 🔺 Rising |
| 2026-12-30 03:08:59 | Kuda Oya (Kirindi Oya) | 2.44 | 🟢 Normal | 0.315 | 🔺 Rising |
| 2026-12-30 03:08:44 | Thanamalwila (Kirindi Oya) | 1.88 | 🟢 Normal | 0.272 | 🔺 Rising |
| 2026-12-30 04:04:55 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-30 04:01:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.44 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-30 04:04:31 | Moragaswewa (Deduru Oya) | 0.84 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-30 04:06:49 | Putupaula (Kalu Ganga) | 0.61 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-30 04:03:26 | Rathnapura (Kalu Ganga) | 1.46 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-30 03:01:07 | Padiyathalawa (Maduru Oya) | 1.12 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-29 18:01:37 | Galgamuwa (Mee Oya) | 0.84 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 03:08:54 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 02:03:01 | Horowpothana (Yan Oya) | 2.58 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 03:59:57 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:26:36 | Nawalapitiya (Mahaweli Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-30 04:01:51 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-30 04:04:24 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-30 04:02:27 | Dunamale (Aththanagalu Oya) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-30 04:06:03 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-30 04:01:17 | Manampitiya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 18:07:48 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:03:16 | Urawa (Nilwala Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 04:01:22 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | -0.010 |  |
| 2026-12-30 03:07:22 | Pitabeddara (Nilwala Ganga) | 0.79 | 🟢 Normal | -0.019 |  |
| 2026-12-30 04:09:33 | Baddegama (Gin Ganga) | 1.56 | 🟢 Normal | -0.019 |  |
| 2026-12-30 04:06:02 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | -0.020 |  |
| 2026-12-30 04:04:20 | Magura (Kalu Ganga) | 2.00 | 🟢 Normal | -0.029 |  |
| 2026-12-30 04:11:31 | Panadugama (Nilwala Ganga) | 3.41 | 🟢 Normal | -0.036 |  |
| 2026-12-29 18:00:13 | Weraganthota (Mahaweli Ganga) | -1.30 | 🟢 Normal | -0.040 |  |
| 2026-12-30 04:01:35 | Peradeniya (Mahaweli Ganga) | 2.09 | 🟢 Normal | -0.042 |  |
| 2026-12-30 03:13:43 | Deraniyagala (Kelani Ganga) | 0.85 | 🟢 Normal | -0.115 |  |
| 2026-12-30 04:03:22 | Glencourse (Kelani Ganga) | 10.77 | 🟢 Normal | -0.130 |  |
| 2026-12-30 03:01:08 | Nakkala (Kumbukkan Oya) | 2.10 | 🟢 Normal | -0.151 |  |
| 2026-12-30 04:08:16 | Thaldena (Mahaweli Ganga) | 2.26 | 🟢 Normal | -0.207 |  |
| 2026-12-30 04:13:12 | Holombuwa (Kelani Ganga) | 1.03 | 🟢 Normal | -0.295 |  |
| 2026-12-30 04:05:49 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | -0.352 |  |
| 2026-12-30 04:05:28 | Siyambalanduwa (Heda Oya) | 3.61 | 🟢 Normal | -0.411 |  |
| 2026-12-30 04:06:49 | Thalgahagoda (Nilwala Ganga) | 0.57 | 🟢 Normal | -108.000 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)