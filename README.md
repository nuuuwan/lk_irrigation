# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--23_21:32:51-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,696 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 21:32:51 | Magura (Kalu Ganga) | 1.94 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-23 21:24:18 | Glencourse (Kelani Ganga) | 8.96 | 🟢 Normal | -2.669 |  |
| 2026-12-23 21:20:11 | Pitabeddara (Nilwala Ganga) | 1.50 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-23 21:20:04 | Panadugama (Nilwala Ganga) | 3.70 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-23 21:14:44 | Moragaswewa (Deduru Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:10:17 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 21:09:22 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:08:52 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:08:13 | Baddegama (Gin Ganga) | 1.62 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-23 21:07:52 | Moragaswewa (Deduru Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:06:18 | Hanwella (Kelani Ganga) | 0.83 | 🟢 Normal | -0.029 |  |
| 2026-12-23 21:05:50 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:05:43 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 21:05:39 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:05:37 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:05:22 | Thawalama (Gin Ganga) | 1.73 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 21:05:14 | Badalgama (Maha Oya) | 2.36 | 🟢 Normal | -0.010 |  |
| 2026-12-23 21:04:43 | Urawa (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-23 21:04:22 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.049 |  |
| 2026-12-23 21:04:04 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | -2.669 |  |
| 2026-12-23 21:03:55 | Putupaula (Kalu Ganga) | 0.30 | 🟢 Normal | -0.100 |  |
| 2026-12-23 21:03:47 | Ellagawa (Kalu Ganga) | 4.45 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:03:04 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:02:57 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:02:36 | Dunamale (Aththanagalu Oya) | 1.08 | 🟢 Normal | -0.040 |  |
| 2026-12-23 21:02:33 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:02:25 | Thalgahagoda (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:02:25 | Padiyathalawa (Maduru Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:02:24 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.030 |  |
| 2026-12-23 21:02:17 | Peradeniya (Mahaweli Ganga) | 1.99 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-23 21:02:15 | Rathnapura (Kalu Ganga) | 1.28 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-23 21:02:14 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-23 21:02:09 | Manampitiya (Mahaweli Ganga) | 1.37 | 🟢 Normal | -0.020 |  |
| 2026-12-23 21:02:08 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:01:15 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | -0.014 |  |
| 2026-12-23 21:00:55 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-23 21:00:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.21 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-23 21:00:33 | Nakkala (Kumbukkan Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:00:14 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 21:02:17 | Peradeniya (Mahaweli Ganga) | 1.99 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-23 21:32:51 | Magura (Kalu Ganga) | 1.94 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-23 21:08:13 | Baddegama (Gin Ganga) | 1.62 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-23 21:20:11 | Pitabeddara (Nilwala Ganga) | 1.50 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-23 21:02:14 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-23 21:02:15 | Rathnapura (Kalu Ganga) | 1.28 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-23 21:20:04 | Panadugama (Nilwala Ganga) | 3.70 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-23 21:04:43 | Urawa (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-23 21:00:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.21 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-23 21:00:55 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-23 21:00:14 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 21:05:22 | Thawalama (Gin Ganga) | 1.73 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 21:05:43 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 21:10:17 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 18:04:10 | Weraganthota (Mahaweli Ganga) | -1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:00:33 | Nakkala (Kumbukkan Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:14:44 | Moragaswewa (Deduru Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:08:52 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:02:33 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:03:13 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:03:47 | Ellagawa (Kalu Ganga) | 4.45 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:02:25 | Padiyathalawa (Maduru Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:02:08 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:05:39 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:09:22 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:05:50 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:02:25 | Thalgahagoda (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:02:57 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:03:04 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-23 21:05:14 | Badalgama (Maha Oya) | 2.36 | 🟢 Normal | -0.010 |  |
| 2026-12-23 21:01:15 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | -0.014 |  |
| 2026-12-23 21:02:09 | Manampitiya (Mahaweli Ganga) | 1.37 | 🟢 Normal | -0.020 |  |
| 2026-12-23 18:03:18 | Thanthirimale (Malwathu Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-23 21:06:18 | Hanwella (Kelani Ganga) | 0.83 | 🟢 Normal | -0.029 |  |
| 2026-12-23 21:02:24 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.030 |  |
| 2026-12-23 21:02:36 | Dunamale (Aththanagalu Oya) | 1.08 | 🟢 Normal | -0.040 |  |
| 2026-12-23 21:04:22 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.049 |  |
| 2026-12-23 21:03:55 | Putupaula (Kalu Ganga) | 0.30 | 🟢 Normal | -0.100 |  |
| 2026-12-23 21:24:18 | Glencourse (Kelani Ganga) | 8.96 | 🟢 Normal | -2.669 |  |

## River Water Level Charts by Station

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)