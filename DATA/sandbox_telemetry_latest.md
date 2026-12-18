# sandbox_telemetry_parse — 2026-12-18 06:46:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5547159 lines=12035
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5409 |
| `process_role_sample` | 5409 |
| `store_fuse_start` | 1207 |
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
| `chromeBrowserPssKb` | {'int': 5409} |
| `chromeGpuPssKb` | {'int': 5409} |
| `chromeOtherPssKb` | {'int': 5409} |
| `chromeProcesses` | {'int': 5409} |
| `chromeProfiles` | {'int': 5409} |
| `chromeRendererMaxPssKb` | {'int': 5409} |
| `chromeRendererPssKb` | {'int': 5409} |
| `chromeRenderers` | {'int': 5409} |
| `chromeTabs` | {'int': 5409} |
| `chromeTabsProbedProfiles` | {'int': 5409} |
| `chromeUtilityPssKb` | {'int': 5409} |
| `desktopPssKb` | {'int': 5409} |
| `hostPssKb` | {'int': 5409} |
| `kind` | {'str': 5409} |
| `memAvailableKb` | {'int': 5409} |
| `memTotalKb` | {'int': 5409} |
| `otherPssKb` | {'int': 5409} |
| `processes` | {'int': 5409} |
| `pssFallbackProcesses` | {'int': 5409} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5409} |
| `boundedLogPssKb` | {'int': 5409} |
| `boxNodeOtherPssKb` | {'int': 5409} |
| `cookiePersistPssKb` | {'int': 5409} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5409} |
| `execDaemonWindowProcesses` | {'int': 5409} |
| `execDaemonWindowPssKb` | {'int': 5409} |
| `kind` | {'str': 5409} |
| `playwrightServerPssKb` | {'int': 5409} |
| `playwrightWorkerPssKb` | {'int': 5409} |
| `sandHostPssKb` | {'int': 5409} |
| `sessionSyncPssKb` | {'int': 5409} |
| `supervisorPssKb` | {'int': 5409} |
| `uaGovernorPssKb` | {'int': 5409} |
| `unrecognizedNodeProcesses` | {'int': 5409} |
| `unrecognizedNodePssKb` | {'int': 5409} |
| `webBotAuthPssKb` | {'int': 5409} |
| `windowRouterPssKb` | {'int': 5409} |
| `xfcePanelPssKb` | {'int': 5409} |
| `xvfbPssKb` | {'int': 5409} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1207} |
| `kind` | {'str': 1207} |
| `source` | {'str': 1207} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5409 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
