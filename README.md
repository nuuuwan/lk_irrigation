# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_05:37:24-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,798 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 05:37:24 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.006 |  |
| 2026-12-16 05:31:34 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-16 05:28:59 | Rathnapura (Kalu Ganga) | 2.47 | 🟢 Normal | -0.029 |  |
| 2026-12-16 05:17:31 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | -0.005 |  |
| 2026-12-16 05:15:50 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 05:11:38 | Magura (Kalu Ganga) | 2.16 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-16 05:11:29 | Thawalama (Gin Ganga) | 2.28 | 🟢 Normal | -0.126 |  |
| 2026-12-16 05:10:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.48 | 🟢 Normal | -0.053 |  |
| 2026-12-16 05:08:26 | Hanwella (Kelani Ganga) | 3.09 | 🟢 Normal | -0.009 |  |
| 2026-12-16 05:07:54 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | -0.011 |  |
| 2026-12-16 05:07:20 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 05:07:03 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 05:06:48 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-16 05:06:18 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 05:06:18 | Nakkala (Kumbukkan Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-16 05:06:11 | Ellagawa (Kalu Ganga) | 6.85 | 🟢 Normal | -0.096 |  |
| 2026-12-16 05:06:11 | Dunamale (Aththanagalu Oya) | 2.51 | 🟢 Normal | -0.037 |  |
| 2026-12-16 05:06:01 | Thaldena (Mahaweli Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-16 05:05:47 | Badalgama (Maha Oya) | 3.29 | 🟢 Normal | -0.010 |  |
| 2026-12-16 05:04:54 | Putupaula (Kalu Ganga) | 1.50 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-16 05:04:46 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 05:04:22 | Deraniyagala (Kelani Ganga) | 0.95 | 🟢 Normal | -0.029 |  |
| 2026-12-16 05:04:18 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 05:03:42 | Manampitiya (Mahaweli Ganga) | 2.98 | 🟢 Normal | 0.000 |  |
| 2026-12-16 05:03:28 | Panadugama (Nilwala Ganga) | 4.45 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-16 05:03:18 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | -0.010 |  |
| 2026-12-16 05:02:43 | Glencourse (Kelani Ganga) | 11.00 | 🟢 Normal | -0.146 |  |
| 2026-12-16 05:02:32 | Katharagama (Menik Ganga) | -0.01 | 🟢 Normal | 0.000 |  |
| 2026-12-16 05:01:44 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | -0.005 |  |
| 2026-12-16 05:01:41 | Moragaswewa (Deduru Oya) | 2.83 | 🟢 Normal | -0.135 |  |
| 2026-12-16 05:01:30 | Giriulla (Maha Oya) | 2.14 | 🟢 Normal | -0.010 |  |
| 2026-12-16 05:01:08 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-16 05:00:40 | Moraketiya (Walawe Ganga) | 3.15 | 🟡 Alert | 0.000 |  |
| 2026-12-16 05:00:38 | Peradeniya (Mahaweli Ganga) | 3.32 | 🟢 Normal | 0.000 |  |
| 2026-12-16 05:00:24 | Wellawaya (Kirindi Oya) | 1.16 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 05:00:40 | Moraketiya (Walawe Ganga) | 3.15 | 🟡 Alert | 0.000 |  |
| 2026-12-16 05:11:38 | Magura (Kalu Ganga) | 2.16 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-16 05:04:54 | Putupaula (Kalu Ganga) | 1.50 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-16 05:01:08 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-16 05:03:28 | Panadugama (Nilwala Ganga) | 4.45 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-16 05:31:34 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-16 05:04:46 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 05:06:48 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-16 05:06:18 | Nakkala (Kumbukkan Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-16 05:15:50 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 05:06:18 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:04:12 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-16 04:02:09 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 05:02:32 | Katharagama (Menik Ganga) | -0.01 | 🟢 Normal | 0.000 |  |
| 2026-12-16 05:03:42 | Manampitiya (Mahaweli Ganga) | 2.98 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:01:30 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-16 05:00:38 | Peradeniya (Mahaweli Ganga) | 3.32 | 🟢 Normal | 0.000 |  |
| 2026-12-16 05:04:18 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 05:07:20 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 05:17:31 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | -0.005 |  |
| 2026-12-16 05:01:44 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | -0.005 |  |
| 2026-12-16 05:37:24 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.006 |  |
| 2026-12-16 05:08:26 | Hanwella (Kelani Ganga) | 3.09 | 🟢 Normal | -0.009 |  |
| 2026-12-16 05:05:47 | Badalgama (Maha Oya) | 3.29 | 🟢 Normal | -0.010 |  |
| 2026-12-16 05:06:01 | Thaldena (Mahaweli Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-16 05:03:18 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | -0.010 |  |
| 2026-12-16 05:00:24 | Wellawaya (Kirindi Oya) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-16 05:01:30 | Giriulla (Maha Oya) | 2.14 | 🟢 Normal | -0.010 |  |
| 2026-12-16 05:07:54 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | -0.011 |  |
| 2026-12-15 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.62 | 🟢 Normal | -0.011 |  |
| 2026-12-16 05:28:59 | Rathnapura (Kalu Ganga) | 2.47 | 🟢 Normal | -0.029 |  |
| 2026-12-16 05:04:22 | Deraniyagala (Kelani Ganga) | 0.95 | 🟢 Normal | -0.029 |  |
| 2026-12-16 05:06:11 | Dunamale (Aththanagalu Oya) | 2.51 | 🟢 Normal | -0.037 |  |
| 2026-12-16 05:10:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.48 | 🟢 Normal | -0.053 |  |
| 2026-12-16 04:06:34 | Siyambalanduwa (Heda Oya) | 1.10 | 🟢 Normal | -0.057 |  |
| 2026-12-16 05:06:11 | Ellagawa (Kalu Ganga) | 6.85 | 🟢 Normal | -0.096 |  |
| 2026-12-16 05:11:29 | Thawalama (Gin Ganga) | 2.28 | 🟢 Normal | -0.126 |  |
| 2026-12-16 05:01:41 | Moragaswewa (Deduru Oya) | 2.83 | 🟢 Normal | -0.135 |  |
| 2026-12-16 05:02:43 | Glencourse (Kelani Ganga) | 11.00 | 🟢 Normal | -0.146 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)