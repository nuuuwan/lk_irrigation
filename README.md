# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_09:30:09-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,995 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 09:30:09 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-06 09:27:06 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:22:20 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:15:14 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | -0.016 |  |
| 2026-12-06 09:13:55 | Padiyathalawa (Maduru Oya) | 1.80 | 🟢 Normal | -0.295 |  |
| 2026-12-06 09:13:00 | Baddegama (Gin Ganga) | 2.36 | 🟢 Normal | -0.035 |  |
| 2026-12-06 09:10:13 | Magura (Kalu Ganga) | 2.14 | 🟢 Normal | -0.018 |  |
| 2026-12-06 09:10:10 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.020 |  |
| 2026-12-06 09:08:38 | Horowpothana (Yan Oya) | 4.91 | 🟢 Normal | 0.147 | 🔺 Rising |
| 2026-12-06 09:08:32 | Galgamuwa (Mee Oya) | 0.71 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-06 09:08:30 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | -0.010 |  |
| 2026-12-06 09:06:33 | Urawa (Nilwala Ganga) | 0.92 | 🟢 Normal | -0.011 |  |
| 2026-12-06 09:05:50 | Rathnapura (Kalu Ganga) | 1.71 | 🟢 Normal | -0.020 |  |
| 2026-12-06 09:05:32 | Glencourse (Kelani Ganga) | 9.85 | 🟢 Normal | -0.019 |  |
| 2026-12-06 09:04:42 | Weraganthota (Mahaweli Ganga) | 1.18 | 🟢 Normal | -0.087 |  |
| 2026-12-06 09:04:37 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:04:34 | Nakkala (Kumbukkan Oya) | 1.54 | 🟢 Normal | -0.019 |  |
| 2026-12-06 09:04:26 | Panadugama (Nilwala Ganga) | 4.73 | 🟢 Normal | -0.049 |  |
| 2026-12-06 09:03:58 | Peradeniya (Mahaweli Ganga) | 2.80 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-06 09:03:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.76 | 🟢 Normal | -0.089 |  |
| 2026-12-06 09:03:42 | Giriulla (Maha Oya) | 1.86 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 09:03:26 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:03:24 | Nagalagam Street (Kelani Ganga) | 0.47 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-06 09:03:20 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.021 |  |
| 2026-12-06 09:03:16 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:56 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:50 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:41 | Hanwella (Kelani Ganga) | 1.70 | 🟢 Normal | -0.020 |  |
| 2026-12-06 09:02:40 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:38 | Dunamale (Aththanagalu Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:30 | Moragaswewa (Deduru Oya) | 4.40 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 09:01:58 | Thawalama (Gin Ganga) | 2.00 | 🟢 Normal | -0.051 |  |
| 2026-12-06 09:01:42 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-06 09:01:21 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:01:20 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:01:12 | Putupaula (Kalu Ganga) | 0.81 | 🟢 Normal | -0.033 |  |
| 2026-12-06 09:01:06 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:00:59 | Pitabeddara (Nilwala Ganga) | 1.65 | 🟢 Normal | -0.042 |  |
| 2026-12-06 09:00:58 | Manampitiya (Mahaweli Ganga) | 4.22 | 🟡 Alert | 0.042 | 🔺 Rising |
| 2026-12-06 09:00:45 | Thanthirimale (Malwathu Oya) | 2.04 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 09:00:58 | Manampitiya (Mahaweli Ganga) | 4.22 | 🟡 Alert | 0.042 | 🔺 Rising |
| 2026-12-06 09:30:09 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-06 09:08:38 | Horowpothana (Yan Oya) | 4.91 | 🟢 Normal | 0.147 | 🔺 Rising |
| 2026-12-06 09:03:58 | Peradeniya (Mahaweli Ganga) | 2.80 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-06 09:03:24 | Nagalagam Street (Kelani Ganga) | 0.47 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-06 09:02:30 | Moragaswewa (Deduru Oya) | 4.40 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 09:03:42 | Giriulla (Maha Oya) | 1.86 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 09:08:32 | Galgamuwa (Mee Oya) | 0.71 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-06 09:03:26 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:01:06 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:01:20 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:40 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:03:16 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:38 | Dunamale (Aththanagalu Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:56 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:50 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:27:06 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:00:45 | Thanthirimale (Malwathu Oya) | 2.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:01:21 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:04:37 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:08:30 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | -0.010 |  |
| 2026-12-06 09:01:42 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-06 09:06:33 | Urawa (Nilwala Ganga) | 0.92 | 🟢 Normal | -0.011 |  |
| 2026-12-06 09:15:14 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | -0.016 |  |
| 2026-12-06 09:10:13 | Magura (Kalu Ganga) | 2.14 | 🟢 Normal | -0.018 |  |
| 2026-12-06 09:04:34 | Nakkala (Kumbukkan Oya) | 1.54 | 🟢 Normal | -0.019 |  |
| 2026-12-06 09:05:32 | Glencourse (Kelani Ganga) | 9.85 | 🟢 Normal | -0.019 |  |
| 2026-12-06 09:10:10 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.020 |  |
| 2026-12-06 09:02:41 | Hanwella (Kelani Ganga) | 1.70 | 🟢 Normal | -0.020 |  |
| 2026-12-06 09:05:50 | Rathnapura (Kalu Ganga) | 1.71 | 🟢 Normal | -0.020 |  |
| 2026-12-06 09:03:20 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.021 |  |
| 2026-12-06 09:01:12 | Putupaula (Kalu Ganga) | 0.81 | 🟢 Normal | -0.033 |  |
| 2026-12-06 09:13:00 | Baddegama (Gin Ganga) | 2.36 | 🟢 Normal | -0.035 |  |
| 2026-12-06 09:00:59 | Pitabeddara (Nilwala Ganga) | 1.65 | 🟢 Normal | -0.042 |  |
| 2026-12-06 09:04:26 | Panadugama (Nilwala Ganga) | 4.73 | 🟢 Normal | -0.049 |  |
| 2026-12-06 09:01:58 | Thawalama (Gin Ganga) | 2.00 | 🟢 Normal | -0.051 |  |
| 2026-12-06 09:04:42 | Weraganthota (Mahaweli Ganga) | 1.18 | 🟢 Normal | -0.087 |  |
| 2026-12-06 09:03:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.76 | 🟢 Normal | -0.089 |  |
| 2026-12-06 09:13:55 | Padiyathalawa (Maduru Oya) | 1.80 | 🟢 Normal | -0.295 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)