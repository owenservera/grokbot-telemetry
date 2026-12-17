# sandbox_telemetry_parse — 2026-12-17 04:08:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4346616 lines=9455
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4238 |
| `process_role_sample` | 4238 |
| `store_fuse_start` | 969 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 4238} |
| `chromeGpuPssKb` | {'int': 4238} |
| `chromeOtherPssKb` | {'int': 4238} |
| `chromeProcesses` | {'int': 4238} |
| `chromeProfiles` | {'int': 4238} |
| `chromeRendererMaxPssKb` | {'int': 4238} |
| `chromeRendererPssKb` | {'int': 4238} |
| `chromeRenderers` | {'int': 4238} |
| `chromeTabs` | {'int': 4238} |
| `chromeTabsProbedProfiles` | {'int': 4238} |
| `chromeUtilityPssKb` | {'int': 4238} |
| `desktopPssKb` | {'int': 4238} |
| `hostPssKb` | {'int': 4238} |
| `kind` | {'str': 4238} |
| `memAvailableKb` | {'int': 4238} |
| `memTotalKb` | {'int': 4238} |
| `otherPssKb` | {'int': 4238} |
| `processes` | {'int': 4238} |
| `pssFallbackProcesses` | {'int': 4238} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4238} |
| `boundedLogPssKb` | {'int': 4238} |
| `boxNodeOtherPssKb` | {'int': 4238} |
| `cookiePersistPssKb` | {'int': 4238} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4238} |
| `execDaemonWindowProcesses` | {'int': 4238} |
| `execDaemonWindowPssKb` | {'int': 4238} |
| `kind` | {'str': 4238} |
| `playwrightServerPssKb` | {'int': 4238} |
| `playwrightWorkerPssKb` | {'int': 4238} |
| `sandHostPssKb` | {'int': 4238} |
| `sessionSyncPssKb` | {'int': 4238} |
| `supervisorPssKb` | {'int': 4238} |
| `uaGovernorPssKb` | {'int': 4238} |
| `unrecognizedNodeProcesses` | {'int': 4238} |
| `unrecognizedNodePssKb` | {'int': 4238} |
| `webBotAuthPssKb` | {'int': 4238} |
| `windowRouterPssKb` | {'int': 4238} |
| `xfcePanelPssKb` | {'int': 4238} |
| `xvfbPssKb` | {'int': 4238} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 969} |
| `kind` | {'str': 969} |
| `source` | {'str': 969} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4238 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
