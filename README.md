# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_18:20:09-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,808 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 18:20:09 | Panadugama (Nilwala Ganga) | 3.57 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:17:55 | Thalgahagoda (Nilwala Ganga) | 0.92 | 🟢 Normal | -0.009 |  |
| 2026-12-11 18:09:17 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.090 |  |
| 2026-12-11 18:07:36 | Panadugama (Nilwala Ganga) | 3.57 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:07:34 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | -0.046 |  |
| 2026-12-11 18:07:00 | Horowpothana (Yan Oya) | 2.50 | 🟢 Normal | -0.036 |  |
| 2026-12-11 18:06:32 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | -0.019 |  |
| 2026-12-11 18:06:17 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | -0.029 |  |
| 2026-12-11 18:06:16 | Dunamale (Aththanagalu Oya) | 1.48 | 🟢 Normal | -0.020 |  |
| 2026-12-11 18:05:44 | Baddegama (Gin Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:05:42 | Baddegama (Gin Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:05:12 | Manampitiya (Mahaweli Ganga) | 3.68 | 🟡 Alert | -0.029 |  |
| 2026-12-11 18:05:05 | Badalgama (Maha Oya) | 3.17 | 🟢 Normal | -0.010 |  |
| 2026-12-11 18:04:52 | Glencourse (Kelani Ganga) | 9.81 | 🟢 Normal | -0.041 |  |
| 2026-12-11 18:04:38 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:04:19 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | -0.020 |  |
| 2026-12-11 18:04:09 | Hanwella (Kelani Ganga) | 1.66 | 🟢 Normal | -0.020 |  |
| 2026-12-11 18:03:35 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:03:32 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:03:25 | Thaldena (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:03:12 | Thawalama (Gin Ganga) | 1.61 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-11 18:02:53 | Galgamuwa (Mee Oya) | 1.68 | 🟢 Normal | -0.054 |  |
| 2026-12-11 18:02:41 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:02:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.27 | 🟢 Normal | -0.010 |  |
| 2026-12-11 18:02:33 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:02:33 | Moragaswewa (Deduru Oya) | 1.98 | 🟢 Normal | -0.098 |  |
| 2026-12-11 18:02:30 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:02:13 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:01:45 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:01:42 | Weraganthota (Mahaweli Ganga) | -0.24 | 🟢 Normal | -0.049 |  |
| 2026-12-11 18:01:35 | Peradeniya (Mahaweli Ganga) | 3.45 | 🟢 Normal | -0.011 |  |
| 2026-12-11 18:01:34 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:01:33 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.041 |  |
| 2026-12-11 18:01:30 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:01:22 | Giriulla (Maha Oya) | 1.97 | 🟢 Normal | -0.020 |  |
| 2026-12-11 18:01:16 | Rathnapura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-11 18:00:40 | Thanthirimale (Malwathu Oya) | 7.07 | 🟠 Minor Flood | -0.021 |  |
| 2026-12-11 18:00:31 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.092 |  |
| 2026-12-11 18:00:29 | Moraketiya (Walawe Ganga) | 1.13 | 🟢 Normal | -0.021 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 18:00:40 | Thanthirimale (Malwathu Oya) | 7.07 | 🟠 Minor Flood | -0.021 |  |
| 2026-12-11 18:05:12 | Manampitiya (Mahaweli Ganga) | 3.68 | 🟡 Alert | -0.029 |  |
| 2026-12-11 18:03:12 | Thawalama (Gin Ganga) | 1.61 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-11 18:01:16 | Rathnapura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-11 18:04:38 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:01:45 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:03:35 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:03:32 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:01:34 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:01:30 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:02:41 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:05:44 | Baddegama (Gin Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:20:09 | Panadugama (Nilwala Ganga) | 3.57 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:03:25 | Thaldena (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:02:13 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:02:30 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:02:33 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-11 18:17:55 | Thalgahagoda (Nilwala Ganga) | 0.92 | 🟢 Normal | -0.009 |  |
| 2026-12-11 18:05:05 | Badalgama (Maha Oya) | 3.17 | 🟢 Normal | -0.010 |  |
| 2026-12-11 18:02:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.27 | 🟢 Normal | -0.010 |  |
| 2026-12-11 18:01:35 | Peradeniya (Mahaweli Ganga) | 3.45 | 🟢 Normal | -0.011 |  |
| 2026-12-11 17:04:26 | Ellagawa (Kalu Ganga) | 5.03 | 🟢 Normal | -0.012 |  |
| 2026-12-11 18:06:32 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | -0.019 |  |
| 2026-12-11 18:06:16 | Dunamale (Aththanagalu Oya) | 1.48 | 🟢 Normal | -0.020 |  |
| 2026-12-11 18:04:19 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | -0.020 |  |
| 2026-12-11 18:04:09 | Hanwella (Kelani Ganga) | 1.66 | 🟢 Normal | -0.020 |  |
| 2026-12-11 18:01:22 | Giriulla (Maha Oya) | 1.97 | 🟢 Normal | -0.020 |  |
| 2026-12-11 18:00:29 | Moraketiya (Walawe Ganga) | 1.13 | 🟢 Normal | -0.021 |  |
| 2026-12-11 18:06:17 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | -0.029 |  |
| 2026-12-11 18:07:00 | Horowpothana (Yan Oya) | 2.50 | 🟢 Normal | -0.036 |  |
| 2026-12-11 18:01:33 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.041 |  |
| 2026-12-11 18:04:52 | Glencourse (Kelani Ganga) | 9.81 | 🟢 Normal | -0.041 |  |
| 2026-12-11 18:07:34 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | -0.046 |  |
| 2026-12-11 18:01:42 | Weraganthota (Mahaweli Ganga) | -0.24 | 🟢 Normal | -0.049 |  |
| 2026-12-11 18:02:53 | Galgamuwa (Mee Oya) | 1.68 | 🟢 Normal | -0.054 |  |
| 2026-12-11 18:09:17 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.090 |  |
| 2026-12-11 18:00:31 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.092 |  |
| 2026-12-11 18:02:33 | Moragaswewa (Deduru Oya) | 1.98 | 🟢 Normal | -0.098 |  |
| 2026-12-11 17:14:00 | Magura (Kalu Ganga) | 1.46 | 🟢 Normal | -18.000 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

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

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)