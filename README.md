# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_11:22:29-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,986 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟡 Thalgahagoda — Alert; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 11:22:29 | Rathnapura (Kalu Ganga) | 1.94 | 🟢 Normal | -0.024 |  |
| 2026-12-07 11:19:44 | Horowpothana (Yan Oya) | 6.10 | 🟡 Alert | 0.000 |  |
| 2026-12-07 11:19:11 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-07 11:11:41 | Dunamale (Aththanagalu Oya) | 1.98 | 🟢 Normal | -0.017 |  |
| 2026-12-07 11:08:58 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-07 11:07:28 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | -0.089 |  |
| 2026-12-07 11:07:15 | Panadugama (Nilwala Ganga) | 5.95 | 🟡 Alert | -0.046 |  |
| 2026-12-07 11:07:13 | Glencourse (Kelani Ganga) | 10.25 | 🟢 Normal | -0.085 |  |
| 2026-12-07 11:07:12 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | -0.028 |  |
| 2026-12-07 11:06:53 | Holombuwa (Kelani Ganga) | 1.72 | 🟢 Normal | 0.446 | 🔺 Rising |
| 2026-12-07 11:06:31 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | -0.180 |  |
| 2026-12-07 11:06:03 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-07 11:05:57 | Pitabeddara (Nilwala Ganga) | 1.82 | 🟢 Normal | -0.074 |  |
| 2026-12-07 11:05:40 | Badalgama (Maha Oya) | 3.52 | 🟢 Normal | -0.071 |  |
| 2026-12-07 11:05:28 | Manampitiya (Mahaweli Ganga) | 4.61 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 11:05:26 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 11:05:02 | Magura (Kalu Ganga) | 2.08 | 🟢 Normal | -0.044 |  |
| 2026-12-07 11:04:52 | Moragaswewa (Deduru Oya) | 3.64 | 🟢 Normal | -0.080 |  |
| 2026-12-07 11:04:40 | Peradeniya (Mahaweli Ganga) | 4.63 | 🟢 Normal | -112.500 |  |
| 2026-12-07 11:04:35 | Hanwella (Kelani Ganga) | 2.27 | 🟢 Normal | -0.039 |  |
| 2026-12-07 11:04:08 | Peradeniya (Mahaweli Ganga) | 5.63 | 🟡 Alert | -112.500 |  |
| 2026-12-07 11:03:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.38 | 🟢 Normal | -0.010 |  |
| 2026-12-07 11:03:28 | Siyambalanduwa (Heda Oya) | 3.17 | 🟢 Normal | -0.445 |  |
| 2026-12-07 11:03:20 | Urawa (Nilwala Ganga) | 1.09 | 🟢 Normal | -0.011 |  |
| 2026-12-07 11:03:13 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-07 11:03:10 | Weraganthota (Mahaweli Ganga) | 2.15 | 🟢 Normal | -0.010 |  |
| 2026-12-07 11:03:09 | Deraniyagala (Kelani Ganga) | 1.09 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-07 11:03:05 | Nawalapitiya (Mahaweli Ganga) | 1.80 | 🟢 Normal | -0.100 |  |
| 2026-12-07 11:02:56 | Giriulla (Maha Oya) | 2.34 | 🟢 Normal | -0.039 |  |
| 2026-12-07 11:02:55 | Thalgahagoda (Nilwala Ganga) | 1.69 | 🟡 Alert | 0.011 | 🔺 Rising |
| 2026-12-07 11:02:52 | Nakkala (Kumbukkan Oya) | 2.17 | 🟢 Normal | -0.080 |  |
| 2026-12-07 11:02:43 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-07 11:02:26 | Galgamuwa (Mee Oya) | 1.37 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-07 11:02:07 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-07 11:02:05 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | -0.221 |  |
| 2026-12-07 11:01:56 | Putupaula (Kalu Ganga) | 0.88 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-07 11:01:47 | Yaka Wewa (Ma Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-07 11:01:46 | Thaldena (Mahaweli Ganga) | 1.39 | 🟢 Normal | -0.072 |  |
| 2026-12-07 11:01:14 | Ellagawa (Kalu Ganga) | 5.96 | 🟢 Normal | -0.020 |  |
| 2026-12-07 11:00:50 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-07 11:00:25 | Thanthirimale (Malwathu Oya) | 1.99 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 11:05:28 | Manampitiya (Mahaweli Ganga) | 4.61 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 11:02:55 | Thalgahagoda (Nilwala Ganga) | 1.69 | 🟡 Alert | 0.011 | 🔺 Rising |
| 2026-12-07 11:19:44 | Horowpothana (Yan Oya) | 6.10 | 🟡 Alert | 0.000 |  |
| 2026-12-07 11:07:15 | Panadugama (Nilwala Ganga) | 5.95 | 🟡 Alert | -0.046 |  |
| 2026-12-07 11:06:53 | Holombuwa (Kelani Ganga) | 1.72 | 🟢 Normal | 0.446 | 🔺 Rising |
| 2026-12-07 11:03:09 | Deraniyagala (Kelani Ganga) | 1.09 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-07 11:00:50 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-07 11:02:26 | Galgamuwa (Mee Oya) | 1.37 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-07 11:01:56 | Putupaula (Kalu Ganga) | 0.88 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-07 11:06:03 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-07 11:05:26 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 11:03:13 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-07 11:01:47 | Yaka Wewa (Ma Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-07 11:02:07 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-07 11:19:11 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-07 11:08:58 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-07 11:03:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.38 | 🟢 Normal | -0.010 |  |
| 2026-12-07 11:03:10 | Weraganthota (Mahaweli Ganga) | 2.15 | 🟢 Normal | -0.010 |  |
| 2026-12-07 11:00:25 | Thanthirimale (Malwathu Oya) | 1.99 | 🟢 Normal | -0.010 |  |
| 2026-12-07 11:03:20 | Urawa (Nilwala Ganga) | 1.09 | 🟢 Normal | -0.011 |  |
| 2026-12-07 11:11:41 | Dunamale (Aththanagalu Oya) | 1.98 | 🟢 Normal | -0.017 |  |
| 2026-12-07 11:01:14 | Ellagawa (Kalu Ganga) | 5.96 | 🟢 Normal | -0.020 |  |
| 2026-12-07 11:22:29 | Rathnapura (Kalu Ganga) | 1.94 | 🟢 Normal | -0.024 |  |
| 2026-12-07 11:07:12 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | -0.028 |  |
| 2026-12-07 11:04:35 | Hanwella (Kelani Ganga) | 2.27 | 🟢 Normal | -0.039 |  |
| 2026-12-07 11:02:56 | Giriulla (Maha Oya) | 2.34 | 🟢 Normal | -0.039 |  |
| 2026-12-07 11:05:02 | Magura (Kalu Ganga) | 2.08 | 🟢 Normal | -0.044 |  |
| 2026-12-07 11:05:40 | Badalgama (Maha Oya) | 3.52 | 🟢 Normal | -0.071 |  |
| 2026-12-07 11:01:46 | Thaldena (Mahaweli Ganga) | 1.39 | 🟢 Normal | -0.072 |  |
| 2026-12-07 11:05:57 | Pitabeddara (Nilwala Ganga) | 1.82 | 🟢 Normal | -0.074 |  |
| 2026-12-07 11:04:52 | Moragaswewa (Deduru Oya) | 3.64 | 🟢 Normal | -0.080 |  |
| 2026-12-07 11:02:52 | Nakkala (Kumbukkan Oya) | 2.17 | 🟢 Normal | -0.080 |  |
| 2026-12-07 11:07:13 | Glencourse (Kelani Ganga) | 10.25 | 🟢 Normal | -0.085 |  |
| 2026-12-07 11:07:28 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | -0.089 |  |
| 2026-12-07 11:03:05 | Nawalapitiya (Mahaweli Ganga) | 1.80 | 🟢 Normal | -0.100 |  |
| 2026-12-07 11:06:31 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | -0.180 |  |
| 2026-12-07 11:02:05 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | -0.221 |  |
| 2026-12-07 11:03:28 | Siyambalanduwa (Heda Oya) | 3.17 | 🟢 Normal | -0.445 |  |
| 2026-12-07 11:04:40 | Peradeniya (Mahaweli Ganga) | 4.63 | 🟢 Normal | -112.500 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)