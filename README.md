# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_07:03:39-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,207 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **27** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 07:03:39 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:03:38 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.42 | 🟢 Normal | -0.022 |  |
| 2027-01-01 07:03:36 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:03:14 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:02:59 | Moragaswewa (Deduru Oya) | 0.50 | 🟢 Normal | -0.020 |  |
| 2027-01-01 07:02:58 | Peradeniya (Mahaweli Ganga) | 1.80 | 🟢 Normal | -0.021 |  |
| 2027-01-01 07:02:55 | Ellagawa (Kalu Ganga) | 4.68 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2027-01-01 07:02:48 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.033 |  |
| 2027-01-01 07:02:41 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | -0.010 |  |
| 2027-01-01 07:02:39 | Manampitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.069 |  |
| 2027-01-01 07:02:37 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:02:19 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:02:08 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:02:04 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.413 | 🔺 Rising |
| 2027-01-01 07:02:02 | Glencourse (Kelani Ganga) | 9.25 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:01:46 | Siyambalanduwa (Heda Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2027-01-01 07:01:42 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:01:24 | Nakkala (Kumbukkan Oya) | 1.64 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 07:00:54 | Magura (Kalu Ganga) | 1.51 | 🟢 Normal | -0.011 |  |
| 2027-01-01 07:00:18 | Weraganthota (Mahaweli Ganga) | -0.33 | 🟢 Normal | 0.194 | 🔺 Rising |
| 2027-01-01 06:59:29 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | -0.067 |  |
| 2027-01-01 06:32:35 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | -0.001 |  |
| 2027-01-01 06:21:02 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:18:10 | Panadugama (Nilwala Ganga) | 2.98 | 🟢 Normal | -0.010 |  |
| 2027-01-01 06:17:37 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:15:23 | Horowpothana (Yan Oya) | 2.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:14:55 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | -0.067 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 07:02:04 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.413 | 🔺 Rising |
| 2027-01-01 07:00:18 | Weraganthota (Mahaweli Ganga) | -0.33 | 🟢 Normal | 0.194 | 🔺 Rising |
| 2027-01-01 06:10:11 | Baddegama (Gin Ganga) | 1.78 | 🟢 Normal | 0.160 | 🔺 Rising |
| 2027-01-01 06:02:12 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2027-01-01 07:02:55 | Ellagawa (Kalu Ganga) | 4.68 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2027-01-01 06:09:38 | Hanwella (Kelani Ganga) | 0.91 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2027-01-01 06:00:55 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2027-01-01 06:07:03 | Thaldena (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2027-01-01 07:01:24 | Nakkala (Kumbukkan Oya) | 1.64 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 06:02:29 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:02:19 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:01:42 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:03:14 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:15:23 | Horowpothana (Yan Oya) | 2.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:07:00 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:02:37 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:03:36 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:02:08 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:02:02 | Glencourse (Kelani Ganga) | 9.25 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:03:39 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:02:30 | Katharagama (Menik Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:04:00 | Badalgama (Maha Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:05:58 | Holombuwa (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:21:02 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:32:35 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | -0.001 |  |
| 2027-01-01 06:10:33 | Thanamalwila (Kirindi Oya) | 1.47 | 🟢 Normal | -0.010 |  |
| 2027-01-01 06:04:08 | Rathnapura (Kalu Ganga) | 1.29 | 🟢 Normal | -0.010 |  |
| 2027-01-01 06:18:10 | Panadugama (Nilwala Ganga) | 2.98 | 🟢 Normal | -0.010 |  |
| 2027-01-01 07:02:41 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | -0.010 |  |
| 2027-01-01 07:01:46 | Siyambalanduwa (Heda Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2027-01-01 07:00:54 | Magura (Kalu Ganga) | 1.51 | 🟢 Normal | -0.011 |  |
| 2027-01-01 07:02:59 | Moragaswewa (Deduru Oya) | 0.50 | 🟢 Normal | -0.020 |  |
| 2027-01-01 07:02:58 | Peradeniya (Mahaweli Ganga) | 1.80 | 🟢 Normal | -0.021 |  |
| 2027-01-01 07:03:38 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.42 | 🟢 Normal | -0.022 |  |
| 2027-01-01 07:02:48 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.033 |  |
| 2027-01-01 06:59:29 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | -0.067 |  |
| 2027-01-01 07:02:39 | Manampitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.069 |  |
| 2027-01-01 06:03:10 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | -0.268 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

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

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)