# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_10:23:51-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,495 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 10:23:51 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:18:34 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:15:05 | Thalgahagoda (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.027 |  |
| 2026-12-11 10:13:01 | Horowpothana (Yan Oya) | 2.88 | 🟢 Normal | -0.058 |  |
| 2026-12-11 10:09:45 | Dunamale (Aththanagalu Oya) | 1.53 | 🟢 Normal | -0.009 |  |
| 2026-12-11 10:09:01 | Moragaswewa (Deduru Oya) | 3.31 | 🟢 Normal | -0.137 |  |
| 2026-12-11 10:07:35 | Badalgama (Maha Oya) | 3.25 | 🟢 Normal | -0.019 |  |
| 2026-12-11 10:07:29 | Peradeniya (Mahaweli Ganga) | 2.98 | 🟢 Normal | -0.009 |  |
| 2026-12-11 10:07:24 | Rathnapura (Kalu Ganga) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:06:23 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.028 |  |
| 2026-12-11 10:06:03 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-11 10:06:00 | Padiyathalawa (Maduru Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:05:55 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:05:53 | Panadugama (Nilwala Ganga) | 3.63 | 🟢 Normal | -0.020 |  |
| 2026-12-11 10:05:49 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:05:02 | Holombuwa (Kelani Ganga) | 0.92 | 🟢 Normal | -0.021 |  |
| 2026-12-11 10:04:53 | Baddegama (Gin Ganga) | 1.31 | 🟢 Normal | -0.020 |  |
| 2026-12-11 10:04:51 | Thaldena (Mahaweli Ganga) | 1.10 | 🟢 Normal | -0.019 |  |
| 2026-12-11 10:04:40 | Thanamalwila (Kirindi Oya) | 1.20 | 🟢 Normal | -0.020 |  |
| 2026-12-11 10:03:59 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:03:57 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:03:35 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:03:31 | Galgamuwa (Mee Oya) | 1.97 | 🟢 Normal | -0.022 |  |
| 2026-12-11 10:03:17 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 10:03:15 | Hanwella (Kelani Ganga) | 1.79 | 🟢 Normal | -0.020 |  |
| 2026-12-11 10:03:03 | Giriulla (Maha Oya) | 2.10 | 🟢 Normal | -0.029 |  |
| 2026-12-11 10:02:59 | Weraganthota (Mahaweli Ganga) | 0.61 | 🟢 Normal | -0.099 |  |
| 2026-12-11 10:02:55 | Katharagama (Menik Ganga) | 1.46 | 🟢 Normal | -0.010 |  |
| 2026-12-11 10:02:48 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:02:48 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:02:39 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.079 |  |
| 2026-12-11 10:02:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:02:22 | Thanthirimale (Malwathu Oya) | 7.20 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-11 10:02:09 | Nakkala (Kumbukkan Oya) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:02:06 | Glencourse (Kelani Ganga) | 10.04 | 🟢 Normal | -0.021 |  |
| 2026-12-11 10:01:47 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:01:21 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:00:56 | Manampitiya (Mahaweli Ganga) | 4.09 | 🟡 Alert | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 10:02:22 | Thanthirimale (Malwathu Oya) | 7.20 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-11 10:00:56 | Manampitiya (Mahaweli Ganga) | 4.09 | 🟡 Alert | -0.020 |  |
| 2026-12-11 10:06:03 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-11 10:03:17 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 10:02:09 | Nakkala (Kumbukkan Oya) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:02:48 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:01:47 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:23:51 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:02:48 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:03:35 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:05:55 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:06:00 | Padiyathalawa (Maduru Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:01:21 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:05:49 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:07:24 | Rathnapura (Kalu Ganga) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:03:59 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:03:57 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:18:34 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:02:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:09:45 | Dunamale (Aththanagalu Oya) | 1.53 | 🟢 Normal | -0.009 |  |
| 2026-12-11 10:07:29 | Peradeniya (Mahaweli Ganga) | 2.98 | 🟢 Normal | -0.009 |  |
| 2026-12-11 10:02:55 | Katharagama (Menik Ganga) | 1.46 | 🟢 Normal | -0.010 |  |
| 2026-12-11 09:20:33 | Magura (Kalu Ganga) | 1.51 | 🟢 Normal | -0.017 |  |
| 2026-12-11 10:07:35 | Badalgama (Maha Oya) | 3.25 | 🟢 Normal | -0.019 |  |
| 2026-12-11 10:04:51 | Thaldena (Mahaweli Ganga) | 1.10 | 🟢 Normal | -0.019 |  |
| 2026-12-11 10:03:15 | Hanwella (Kelani Ganga) | 1.79 | 🟢 Normal | -0.020 |  |
| 2026-12-11 10:05:53 | Panadugama (Nilwala Ganga) | 3.63 | 🟢 Normal | -0.020 |  |
| 2026-12-11 10:04:53 | Baddegama (Gin Ganga) | 1.31 | 🟢 Normal | -0.020 |  |
| 2026-12-11 10:04:40 | Thanamalwila (Kirindi Oya) | 1.20 | 🟢 Normal | -0.020 |  |
| 2026-12-11 10:02:06 | Glencourse (Kelani Ganga) | 10.04 | 🟢 Normal | -0.021 |  |
| 2026-12-11 10:05:02 | Holombuwa (Kelani Ganga) | 0.92 | 🟢 Normal | -0.021 |  |
| 2026-12-11 10:03:31 | Galgamuwa (Mee Oya) | 1.97 | 🟢 Normal | -0.022 |  |
| 2026-12-11 10:15:05 | Thalgahagoda (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.027 |  |
| 2026-12-11 10:06:23 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.028 |  |
| 2026-12-11 10:03:03 | Giriulla (Maha Oya) | 2.10 | 🟢 Normal | -0.029 |  |
| 2026-12-11 10:13:01 | Horowpothana (Yan Oya) | 2.88 | 🟢 Normal | -0.058 |  |
| 2026-12-11 10:02:39 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.079 |  |
| 2026-12-11 10:02:59 | Weraganthota (Mahaweli Ganga) | 0.61 | 🟢 Normal | -0.099 |  |
| 2026-12-11 10:09:01 | Moragaswewa (Deduru Oya) | 3.31 | 🟢 Normal | -0.137 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)