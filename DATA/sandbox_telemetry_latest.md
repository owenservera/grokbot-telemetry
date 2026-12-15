# sandbox_telemetry_parse — 2026-12-15 03:56:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2214059 lines=4866
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2161 |
| `process_role_sample` | 2161 |
| `store_fuse_start` | 536 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2161} |
| `chromeGpuPssKb` | {'int': 2161} |
| `chromeOtherPssKb` | {'int': 2161} |
| `chromeProcesses` | {'int': 2161} |
| `chromeProfiles` | {'int': 2161} |
| `chromeRendererMaxPssKb` | {'int': 2161} |
| `chromeRendererPssKb` | {'int': 2161} |
| `chromeRenderers` | {'int': 2161} |
| `chromeTabs` | {'int': 2161} |
| `chromeTabsProbedProfiles` | {'int': 2161} |
| `chromeUtilityPssKb` | {'int': 2161} |
| `desktopPssKb` | {'int': 2161} |
| `hostPssKb` | {'int': 2161} |
| `kind` | {'str': 2161} |
| `memAvailableKb` | {'int': 2161} |
| `memTotalKb` | {'int': 2161} |
| `otherPssKb` | {'int': 2161} |
| `processes` | {'int': 2161} |
| `pssFallbackProcesses` | {'int': 2161} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2161} |
| `boundedLogPssKb` | {'int': 2161} |
| `boxNodeOtherPssKb` | {'int': 2161} |
| `cookiePersistPssKb` | {'int': 2161} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2161} |
| `execDaemonWindowProcesses` | {'int': 2161} |
| `execDaemonWindowPssKb` | {'int': 2161} |
| `kind` | {'str': 2161} |
| `playwrightServerPssKb` | {'int': 2161} |
| `playwrightWorkerPssKb` | {'int': 2161} |
| `sandHostPssKb` | {'int': 2161} |
| `sessionSyncPssKb` | {'int': 2161} |
| `supervisorPssKb` | {'int': 2161} |
| `uaGovernorPssKb` | {'int': 2161} |
| `unrecognizedNodeProcesses` | {'int': 2161} |
| `unrecognizedNodePssKb` | {'int': 2161} |
| `webBotAuthPssKb` | {'int': 2161} |
| `windowRouterPssKb` | {'int': 2161} |
| `xfcePanelPssKb` | {'int': 2161} |
| `xvfbPssKb` | {'int': 2161} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 536} |
| `kind` | {'str': 536} |
| `source` | {'str': 536} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2161 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
