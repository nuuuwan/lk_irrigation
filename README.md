# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_15:07:08-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,799 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **31** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 15:07:08 | Galgamuwa (Mee Oya) | 2.55 | 🟢 Normal | -0.048 |  |
| 2026-12-10 15:06:19 | Katharagama (Menik Ganga) | 1.76 | 🟢 Normal | -0.096 |  |
| 2026-12-10 15:05:29 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | -0.040 |  |
| 2026-12-10 15:05:11 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | -0.030 |  |
| 2026-12-10 15:04:41 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:04:03 | Panadugama (Nilwala Ganga) | 3.92 | 🟢 Normal | -0.020 |  |
| 2026-12-10 15:04:03 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:03:57 | Nakkala (Kumbukkan Oya) | 2.01 | 🟢 Normal | -0.029 |  |
| 2026-12-10 15:03:53 | Thanthirimale (Malwathu Oya) | 6.51 | 🟡 Alert | 0.061 | 🔺 Rising |
| 2026-12-10 15:03:52 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | -0.051 |  |
| 2026-12-10 15:03:50 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | -0.011 |  |
| 2026-12-10 15:02:57 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | -0.071 |  |
| 2026-12-10 15:02:50 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-10 15:02:47 | Siyambalanduwa (Heda Oya) | 1.51 | 🟢 Normal | -0.038 |  |
| 2026-12-10 15:02:40 | Hanwella (Kelani Ganga) | 2.13 | 🟢 Normal | -0.030 |  |
| 2026-12-10 15:02:33 | Nawalapitiya (Mahaweli Ganga) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:02:33 | Glencourse (Kelani Ganga) | 10.24 | 🟢 Normal | -0.044 |  |
| 2026-12-10 15:02:22 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:02:20 | Moragaswewa (Deduru Oya) | 4.50 | 🟢 Normal | -0.080 |  |
| 2026-12-10 15:02:17 | Pitabeddara (Nilwala Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:02:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.32 | 🟢 Normal | -0.021 |  |
| 2026-12-10 15:02:05 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:02:04 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 15:02:00 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:01:34 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | -0.030 |  |
| 2026-12-10 15:01:25 | Giriulla (Maha Oya) | 2.78 | 🟢 Normal | -0.053 |  |
| 2026-12-10 15:01:25 | Ellagawa (Kalu Ganga) | 5.49 | 🟢 Normal | -0.031 |  |
| 2026-12-10 15:01:17 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:01:11 | Peradeniya (Mahaweli Ganga) | 3.20 | 🟢 Normal | -0.037 |  |
| 2026-12-10 15:01:04 | Horowpothana (Yan Oya) | 4.70 | 🟢 Normal | -0.376 |  |
| 2026-12-10 15:00:36 | Thaldena (Mahaweli Ganga) | 1.32 | 🟢 Normal | -0.021 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-10 15:03:53 | Thanthirimale (Malwathu Oya) | 6.51 | 🟡 Alert | 0.061 | 🔺 Rising |
| 2026-12-10 14:09:11 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-10 15:02:50 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-10 15:02:04 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 15:02:05 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:02:33 | Nawalapitiya (Mahaweli Ganga) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:01:17 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:02:22 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:02:17 | Pitabeddara (Nilwala Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:04:03 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:05:02 | Padiyathalawa (Maduru Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:04:41 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:07:12 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-10 14:09:33 | Thalgahagoda (Nilwala Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:02:00 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:03:50 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | -0.011 |  |
| 2026-12-10 15:04:03 | Panadugama (Nilwala Ganga) | 3.92 | 🟢 Normal | -0.020 |  |
| 2026-12-10 15:00:36 | Thaldena (Mahaweli Ganga) | 1.32 | 🟢 Normal | -0.021 |  |
| 2026-12-10 15:02:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.32 | 🟢 Normal | -0.021 |  |
| 2026-12-10 14:02:05 | Rathnapura (Kalu Ganga) | 1.77 | 🟢 Normal | -0.026 |  |
| 2026-12-10 15:03:57 | Nakkala (Kumbukkan Oya) | 2.01 | 🟢 Normal | -0.029 |  |
| 2026-12-10 15:05:11 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | -0.030 |  |
| 2026-12-10 15:02:40 | Hanwella (Kelani Ganga) | 2.13 | 🟢 Normal | -0.030 |  |
| 2026-12-10 15:01:34 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | -0.030 |  |
| 2026-12-10 15:01:25 | Ellagawa (Kalu Ganga) | 5.49 | 🟢 Normal | -0.031 |  |
| 2026-12-10 14:05:20 | Badalgama (Maha Oya) | 3.87 | 🟢 Normal | -0.033 |  |
| 2026-12-10 15:01:11 | Peradeniya (Mahaweli Ganga) | 3.20 | 🟢 Normal | -0.037 |  |
| 2026-12-10 15:02:47 | Siyambalanduwa (Heda Oya) | 1.51 | 🟢 Normal | -0.038 |  |
| 2026-12-10 15:05:29 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | -0.040 |  |
| 2026-12-10 15:02:33 | Glencourse (Kelani Ganga) | 10.24 | 🟢 Normal | -0.044 |  |
| 2026-12-10 15:07:08 | Galgamuwa (Mee Oya) | 2.55 | 🟢 Normal | -0.048 |  |
| 2026-12-10 15:03:52 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | -0.051 |  |
| 2026-12-10 15:01:25 | Giriulla (Maha Oya) | 2.78 | 🟢 Normal | -0.053 |  |
| 2026-12-10 15:02:57 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | -0.071 |  |
| 2026-12-10 15:02:20 | Moragaswewa (Deduru Oya) | 4.50 | 🟢 Normal | -0.080 |  |
| 2026-12-10 15:06:19 | Katharagama (Menik Ganga) | 1.76 | 🟢 Normal | -0.096 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |
| 2026-12-10 15:01:04 | Horowpothana (Yan Oya) | 4.70 | 🟢 Normal | -0.376 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)